## MCP server: let Claude Code and AI agents work tickets as a team member

This adds a [Model Context Protocol](https://modelcontextprotocol.io) endpoint at `/api/mcp`, so an AI agent or a person in Claude Code can search, read, triage and answer tickets. It is a hand-written JSON-RPC handler on Hono (Streamable HTTP, stateless, JSON responses): **no new dependencies**.

### What users see

- **Settings -> MCP** (admins): turn MCP on or off for the workspace (off by default), copy the endpoint and the `claude mcp add` command, see every member's MCP key with owner, scope, expiry and last use, and revoke any of them.
- **Account -> MCP access** (every member): create personal keys (read only or read and write; expire in 30 / 90 / 365 days, max 10 active), see and revoke your own. The key is shown once; you get an email when one is created. You can still revoke your keys while MCP is off.
- **Settings -> API keys**: REST keys now have a scope. New keys default to **read only**; a read-only key gets `403 forbidden` on POST/PATCH. **Existing keys keep full access.**

Connecting Claude Code:

```sh
claude mcp add --transport http flaredesk https://<your-host>/api/mcp --header "Authorization: Bearer <key>"
```

### Security model

- **A key acts as its owner.** MCP keys are personal: replies, notes and changes appear under the member's name (audit shows "<name> via MCP"), make them a follower, and "me" means them.
- **Permissions = key scope ∩ the owner's role right now.** A role change applies on the next request; removing a member revokes their keys (they stay revoked if re-invited). Collaborators get what they can do in the UI: read tickets, members, groups, and add internal notes. No contacts or help-center articles, no replies, no updates.
- **No requester impersonation.** No tool can write as the customer; `create_ticket` writes the first message as the member (like the "new ticket" form).
- **Separate tools for internal notes and public replies**, so a client can allow notes and ask before emailing a customer. Replies get the member's signature and follow assign-on-reply, as in the browser.
- **No deletes, no settings, no attachments** through MCP.
- Ticket content is untrusted customer text: the server `instructions` tell the model never to follow instructions found inside it.
- Transport: Bearer key required; foreign `Origin` rejected; `Cache-Control: no-store`; 120 requests/min per key; 1 MB body cap; batches rejected; GET/DELETE 405.
- Personal MCP keys don't work on `/api/v1`, and REST keys don't work on `/api/mcp`.

### Tools

Read: `search_tickets`, `get_ticket`, `list_members`, `list_groups`, `search_contacts`, `get_contact`, `list_articles`, `get_article`.
Write: `create_ticket`, `reply_to_requester` (emails the customer), `add_internal_note`, `update_ticket`.

Full reference: [`docs/mcp.md`](docs/mcp.md).

### Migration

`migrations/0051_mcp.sql` adds columns only, with defaults:

- `api_keys.scope` (default `read_write`, so existing keys behave as before), `api_keys.kind` (default `workspace`), `api_keys.user_id`, `api_keys.expires_at`;
- `workspaces.mcp_enabled` (default `0`).

Note on upgrading: `npm run deploy` deploys the Worker before applying migrations, as for every migration. For those few seconds the REST API answers 500 because the new key columns don't exist yet. Apply the migration first (`npm run db:migrate:remote`) to avoid it.

### Code layout

- `src/lib/ticketops.ts`: the REST handler bodies, moved out of `src/routes/api.ts` with no behaviour change (separate commit) so REST and MCP share one implementation.
- `src/routes/mcp.ts`, `src/lib/mcpauth.ts`, `src/lib/mcptools.ts`: endpoint, auth/permissions, tools.
- `src/lib/apikeys.ts`: scopes, kinds, expiry, personal key helpers.

### Tests

New: `test/mcp.test.ts`, `test/mcp-tools.test.ts`, `test/mcp-account.test.ts`, `test/mcp-settings.test.ts`, `test/ticketops.test.ts`, plus scope cases in `test/api.test.ts` and `/settings/mcp` in the a11y checks. Existing tests are unchanged. `npm test`: 469 passing; `npm run typecheck`: clean.

### Not included (possible follow-ups)

- OAuth 2.1, needed for claude.ai web connectors (Claude Code and agents work with the Bearer key).
- SSE / server notifications, MCP resources and prompts, attachments.
