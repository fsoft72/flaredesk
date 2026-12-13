# Changes

Local log of work on this fork. Not part of upstream pull requests.

## 2026-12-13 - MCP server (branch `feat/mcp-server`)

- Design: `docs/superpowers/specs/2026-12-13-mcp-server-design.md`; plan: `docs/superpowers/plans/2026-12-13-mcp-server.md`; PR body: `docs/superpowers/pr/mcp-server.md`.
- `/api/mcp`: stateless Streamable HTTP MCP endpoint, hand-written JSON-RPC, no new deps.
- Personal MCP keys acting as the member (scope ∩ live role), expiring 30/90/365 days, max 10 per member, email on creation.
- REST API key scopes (`read` / `read_write`); existing keys keep `read_write`, new ones default to `read`.
- REST handler logic moved to `src/lib/ticketops.ts` (no behaviour change).
- 12 tools; collaborators limited to tickets, members, groups and internal notes.
- Account -> MCP access, Settings -> MCP pages; migration `0051_mcp.sql`; docs `docs/mcp.md`.
- Tests: 469 passing (67 new).
