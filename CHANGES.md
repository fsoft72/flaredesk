# Changes

Local log of work on this fork. Not part of upstream pull requests.

## 2026-12-13 - Italian localization (branch feat/italian-locale)

- Added the `it` dictionary to `src/lib/i18n.ts` (web form, portal, help center, CSAT, emails).
- AI reply drafts use Italian for `it` workspaces (`src/lib/ai.ts`).
- Updated the language lists in onboarding, README, user guide and website.
- Added an `it-IT` negotiation assertion in `test/i18n.test.ts`.

## 2026-12-13 - `pnpm dev` works on a fresh clone (branch fab-features)

- The `dev` script now applies the local D1 migrations before starting `wrangler dev`. Without this every page returned 500 (`no such table: workspaces`).


## 2026-12-13 - Europe/Rome time zone suggestion (branch fab-features)

- Added `Europe/Rome` to the business hours time zone suggestions in Settings > SLA (`src/views/settings.tsx`).
- Added a test in `test/settings.test.ts`.
- Upstream PR: https://github.com/Aswincloud/flaredesk/pull/11

## 2026-12-13 - MCP server (branch `feat/mcp-server`, merged into fab-features)

- Design: `docs/superpowers/specs/2026-12-13-mcp-server-design.md`; plan: `docs/superpowers/plans/2026-12-13-mcp-server.md`; PR body: `docs/superpowers/pr/mcp-server.md`.
- `/api/mcp`: stateless Streamable HTTP MCP endpoint, hand-written JSON-RPC, no new deps.
- Personal MCP keys acting as the member (scope ∩ live role), expiring 30/90/365 days, max 10 per member, email on creation.
- REST API key scopes (`read` / `read_write`); existing keys keep `read_write`, new ones default to `read`.
- REST handler logic moved to `src/lib/ticketops.ts` (no behaviour change).
- 12 tools; collaborators limited to tickets, members, groups and internal notes.
- Account -> MCP access, Settings -> MCP pages; migration `0051_mcp.sql`; docs `docs/mcp.md`.
- Upstream PR: https://github.com/Aswincloud/flaredesk/pull/12

## 2026-12-13 - Deploy on tickets.os3.work with Cloudflare Email Sending (branch fab-features)

- `wrangler.jsonc`: enabled the `send_email` binding `EMAIL`.
- Deploy command: `DOMAIN=tickets.os3.work EMAIL_DRIVER=cloudflare EMAIL_FROM=tickets@os3.work npm run deploy:domain`.
- `os3.work` is onboarded on Cloudflare Email Sending (SPF/DKIM on `cf-bounce.os3.work`).
- Inbound mail: Email Routing enabled on the subdomain `tickets.os3.work` only (apex `os3.work` MX untouched), subaddressing on, literal rules `tickets@tickets.os3.work` and `os3@tickets.os3.work` -> Worker `flaredesk`.
- Deploy command now also sets `INBOUND_DOMAIN=tickets.os3.work`.
