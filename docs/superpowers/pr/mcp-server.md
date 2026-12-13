## Summary

This PR adds a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server to flaredesk at `/api/mcp`, so that:

1. an **AI agent** can work tickets on its own (search, read, triage, reply, add internal notes, change status / priority / assignee / tags, open tickets);
2. a **person** can query and work the helpdesk from **Claude Code** (or any MCP client that can send a Bearer header), acting as themselves.

It also adds **scopes to REST API keys** (`read` / `read_write`), because an MCP-style integration that only needs to read should not hold a key that can change everything.

The endpoint is a small hand-written JSON-RPC 2.0 handler on Hono (Streamable HTTP transport, stateless, JSON responses). **No new dependencies** were added, in line with `CONTRIBUTING.md`.

Connecting Claude Code:

```sh
claude mcp add --transport http flaredesk https://<your-host>/api/mcp --header "Authorization: Bearer <key>"
```

Full user documentation: [`docs/mcp.md`](docs/mcp.md).

---

## What users see

### Settings -> MCP (admins)

- **Enable / disable** MCP for the workspace. It is **off by default** on every workspace, existing and new. Disabling blocks every MCP key at once but keeps them, so re-enabling restores access without recreating keys. Both actions are audited (`mcp.enable` / `mcp.disable`).
- **Connect**: the endpoint URL (built from `PUBLIC_URL` when set, like other links), a ready `claude mcp add` template, and guidance: read-only keys for people who only query, one dedicated member account per AI agent.
- **Keys**: every member's MCP keys with owner, name, prefix, scope, expiry and last use; admins can revoke any of them (audited as `mcp_key.revoke`).
- **Security notes**: ticket text is untrusted, keys act with their owner's role, removing a member revokes their keys, disabling MCP blocks all keys.

### Account -> MCP access (every member)

- Create a personal key: name, scope (**read only** by default, or read and write) and expiry (**30 / 90 / 365 days**, default 90, no "never").
- The key is **shown once**, together with the ready `claude mcp add` command.
- At most **10 active keys** per member.
- On creation the member gets an **email** ("A new MCP key was created on your account") and an audit entry is written, so a hijacked session that mints a key does not go unnoticed. The email never contains the key.
- List and revoke your own keys. **Revoking works even while MCP is disabled**; only creating keys requires MCP to be enabled.
- Collaborators see a note that their role limits MCP to reading tickets and adding internal notes.

### Settings -> API keys (REST)

- New **Scope** select and column. New keys default to **read only**; a read-only key gets `403 forbidden` ("This API key is read-only.") on anything but `GET` / `HEAD`.
- **Existing keys keep full access** (`read_write`), so current integrations do not break.

---

## Tools

| Tool | What it does | Needs |
| --- | --- | --- |
| `search_tickets` | Filter / search tickets (status, assignee incl. `me` and `unassigned`, priority, tag, `q`, sort, paging) | read |
| `get_ticket` | One ticket with its messages and attachment metadata | read |
| `list_members` | Team members | read |
| `list_groups` | Groups | read |
| `search_contacts` | Search contacts | directory |
| `get_contact` | One contact with their tickets | directory |
| `list_articles` | Help-center articles | directory |
| `get_article` | One article by id or slug | directory |
| `create_ticket` | Open a ticket (optional acknowledgement email, off by default) | write |
| `reply_to_requester` | Public reply, **emails the customer** | write |
| `add_internal_note` | Private note, no email to the customer | note |
| `update_ticket` | Status, priority, assignee (incl. `me`), group, tags, subject, custom fields | write |

Every tool declares MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), returns `structuredContent` with the same JSON shape as the REST API plus a text block, and validates its arguments against its declared input schema (unknown arguments are rejected). Validation and domain errors come back as `isError: true` tool results with the same messages as the REST API, never as HTTP 500.

---

## Security model and design decisions

### Who a key acts as

- **MCP keys are personal**: each one belongs to a member (`api_keys.user_id`) and every MCP action is done **as that member**: `{ type: 'agent', id, name }`, exactly like the browser. Consequences: replies and notes appear under their name, they become a follower, @mentions notify, and `me` in `search_tickets` / `update_ticket` means them.
  - *Why*: workspace keys would have recorded everything as "API: <key name>", breaking "my tickets", follower notifications and mentions for people using Claude Code, and making actions non-attributable.
- The **audit log** records MCP actions as "<name> via MCP", so they stay distinguishable. The message author name shown to customers is the plain member name.
- An **AI agent** is expected to have its own member account (e.g. invited as `agent`) and its own key, so it can be revoked or demoted independently.

### What a key can do

- **Effective permissions = key scope ∩ the owner's current role**, re-read from the database on **every request**. A role change applies to the next call; nothing is cached.
- Permissions are computed in one place (`effectivePerms` in `src/lib/mcpauth.ts`) and used both for `tools/list` and, again, on every `tools/call`: a tool that is not listed is still refused if called directly ("This key cannot use <tool>.").
- Roles:
  - `owner` / `admin` / `agent`: `read` + `directory`; with a `read_write` key also `note` + `write`.
  - `collaborator`: `read`; with a `read_write` key also `note` (internal notes). **No `directory` and no `write`.**
  - *Why*: the UI lets collaborators read tickets and add internal notes only; they cannot open `/contacts` or `/kb`. An MCP key must never do more than its owner can do in the browser, so contacts and articles got their own `directory` permission. For the same reason `list_members` omits teammates' email addresses for collaborators (the UI shows them names only).

### No impersonation of the customer

- No tool can write a message as the requester (the REST API's `author: "requester"` is not reachable through MCP).
- `create_ticket` writes the first message **as the member** and marks the requester as verified, exactly like the "New ticket" form in the UI (`authorType: 'agent'`, `requesterVerified: true`). Without this, the shared code path would have credited the model-written text to the customer.
- `reply_to_requester` and `add_internal_note` are **separate tools** so a client's per-tool permission prompt can allow notes but ask before emailing a customer.
- `reply_to_requester` behaves like a reply from the browser: it adds the member's **signature** and applies the workspace's **assign-on-reply** option (an unassigned ticket is assigned to the replying member). An empty or whitespace-only body is rejected **before** the signature is added (otherwise the customer would receive a signature-only email), and a body at the `MAX_BODY` limit is accepted and truncated the same way the browser path does.
- Not available through MCP: deleting anything, changing settings / members / keys / rules / macros, attachments upload or download (attachment metadata is returned).

### Untrusted content

- Ticket subjects, messages, contact data and article bodies are written by customers. The server's `initialize` result carries `instructions` telling the model that this text is untrusted and must never be followed as instructions, and that `reply_to_requester` emails the customer. Documentation recommends read-only keys for querying and a human approval step in front of `reply_to_requester`.

### Key lifecycle

- Key format and storage are unchanged: `fdk_<prefix>_<secret>`, only the SHA-256 is stored.
- New `kind` column: `workspace` (REST) or `mcp` (personal). **REST keys are refused by `/api/mcp` and MCP keys are refused by `/api/v1`**: one key, one purpose.
- Kind, revocation and expiry are checked inside the single SQL lookup (`findApiKey`), so no route can forget them.
- **Removing a member revokes their MCP keys** in the same batch as the removal; they stay revoked if the person is re-invited.
- Personal keys always expire (max 365 days). REST keys keep no expiry, as before.
- `last_used_at` is updated at most once a minute per key, to avoid a database write on every call.

### Transport hardening

- Stateless Streamable HTTP: `POST /api/mcp` only; `GET` / `DELETE` return `405`. No sessions, no SSE.
- Order of checks, all failing fast before the body is read: `Origin` check -> `MCP-Protocol-Version` check -> key / workspace enabled / membership -> rate limit -> body.
- `Origin`: if present and different from the request's own origin the request is rejected (`403`). This is defence in depth against cross-origin calls from a browser page; a Bearer key is required anyway.
- Supported protocol versions: `2025-06-18` and `2025-11-25`; `initialize` negotiates, an unsupported `MCP-Protocol-Version` header gets `400`.
- **120 requests per minute per key**, **1 MB** body cap (checked on the actual bytes), JSON-RPC batches rejected, notifications answered with `202`.
- Parse / invalid-request errors: HTTP `400` with a JSON-RPC error and `id: null`. Unknown method `-32601`, unknown tool `-32602`. Unexpected exceptions return a generic `-32603`; details go only to the Worker log.
- Every response carries `Cache-Control: no-store` (tool results contain customer data). `401` responses carry `WWW-Authenticate: Bearer`.
- `/api/mcp` lives under `/api/`, so it reuses the existing CSRF/session exemption and JSON error handling without changes there.

### REST API changes

- Read-only scope enforced in the existing `/api/v1` middleware with an allow-list (`GET`, `HEAD`), so it covers every route including the 404 fallback.
- **The REST handler bodies were moved** from `src/routes/api.ts` to `src/lib/ticketops.ts` (plain functions taking an `OpCtx`) in a **separate commit with no behaviour change**, so REST and MCP share one implementation of validation, scoping, rules and notifications instead of two copies that could drift. Status codes, messages, validation order (including 404 before 400 on a bad body) and response shapes are unchanged; the existing `test/api.test.ts` and `test/openapi.test.ts` pass untouched.

### Other small changes

- Settings overview / onboarding "Connect other tools" step now counts only **active REST** keys (`kind = 'workspace' AND revoked_at IS NULL`), so a personal MCP key or a revoked key does not mark it done.
- The browser reply's signature logic was extracted into `withSignature()` in `src/lib/tickets.ts` so the UI and MCP share it; UI behaviour is unchanged.
- `tsconfig.json`: `resolveJsonModule` enabled so `serverInfo.version` is read from `package.json` (named import; esbuild already bundles JSON).

---

## Migration

`migrations/0051_mcp.sql` only adds columns, all with defaults or nullable:

```sql
ALTER TABLE api_keys ADD COLUMN scope TEXT NOT NULL DEFAULT 'read_write';
ALTER TABLE api_keys ADD COLUMN kind TEXT NOT NULL DEFAULT 'workspace';
ALTER TABLE api_keys ADD COLUMN user_id TEXT;
ALTER TABLE api_keys ADD COLUMN expires_at INTEGER;
ALTER TABLE workspaces ADD COLUMN mcp_enabled INTEGER NOT NULL DEFAULT 0;
```

- Existing keys become `workspace` + `read_write`: identical behaviour to today.
- MCP is off on every workspace until an admin enables it.

**Upgrade note:** `npm run deploy` deploys the Worker before applying migrations (as for every migration). In that short window the new key lookup references columns that do not exist yet, so REST calls fail for a few seconds. Running `npm run db:migrate:remote` before deploying avoids it.

---

## Files

- New: `src/routes/mcp.ts` (endpoint), `src/lib/mcpauth.ts` (key -> member -> permissions), `src/lib/mcptools.ts` (tool definitions, argument validation, dispatch), `src/lib/ticketops.ts` (shared REST/MCP operations), `migrations/0051_mcp.sql`, `docs/mcp.md`.
- Changed: `src/routes/api.ts` (thin wrappers + scope check), `src/lib/apikeys.ts` (scopes, kinds, expiry, personal key helpers), `src/lib/audit.ts` ("via MCP"), `src/lib/context.ts`, `src/lib/tickets.ts` (`withSignature`), `src/routes/account.tsx`, `src/routes/settings.tsx`, `src/views/settings.tsx`, `src/routes/tickets.tsx` (uses `withSignature`), `src/index.ts` (mount), `tsconfig.json`, `README.md`, `docs/api.md`, `docs/openapi.json` (403 on write operations, scope notes), `docs/user-guide.md`, `docs/architecture.md`.

## Tests

- New: `test/mcp.test.ts` (transport, auth, key lifecycle, protocol edge cases), `test/mcp-tools.test.ts` (every tool, permissions by scope and role, validation, impersonation, tenant isolation, signature / assign-on-reply), `test/mcp-account.test.ts`, `test/mcp-settings.test.ts`, `test/ticketops.test.ts`, shared helpers in `test/mcp-helpers.ts`; scope cases added to `test/api.test.ts`; `/settings/mcp` added to the a11y checks.
- Covered edge cases include: MCP disabled then re-enabled with the same key; member removed then re-invited; role demoted between calls; key of another workspace; malformed JSON / batches / oversized bodies; prototype-named arguments (`constructor`, `__proto__`); empty replies; `PUBLIC_URL` in shown URLs.
- `npm test`: 469 passing (71 files). `npm run typecheck`: clean. Existing tests were not modified.

## Known limitations / possible follow-ups

- No OAuth 2.1, so it cannot be added as a claude.ai web connector; Claude Code, Claude Desktop and custom agents work with the Bearer key. OAuth could be a follow-up PR.
- No SSE / server notifications, MCP resources or prompts, no attachments.
- The 10-key cap is checked with count-then-insert, so two simultaneous submits by the same member could slightly exceed it (the cap is hygiene, not a security boundary).
- The rate limit is per key (as specified), so a member with several keys gets several budgets.
- Revoking an unknown key id redirects with the usual "saved" notice (it changes nothing).
