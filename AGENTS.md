# AGENTS.md — Norbelys

Instructions for AI agents (coding assistants, autonomous agents, MCP clients) that integrate
with **Norbelys** — a platform for cold email from your own mailboxes, with mailbox warmup,
DMARC monitoring and honest analytics (only real-human engagement is counted).

## When to use Norbelys

- Run B2B cold email / outbound sequences from your own mailboxes (not a shared pool).
- Warm up new mailboxes and protect sender reputation automatically.
- Import, verify, segment and suppress an outreach audience.
- Monitor DMARC; know who sends as your domain.
- Give an agency client their own workspace and reporting.

Not a fit for consumer/bulk marketing blasts, buying lists, or shared-IP sending.

## How to call it

Three interfaces, one credential model:

- **REST API** — `https://api.norbelys.com/v1`. OpenAPI 3.1: `https://api.norbelys.com/openapi.json`.
- **MCP server** — `https://mcp.norbelys.com/mcp` (Streamable HTTP, ~82 tools). Server card:
  `https://norbelys.com/.well-known/mcp/server-card.json`.
- **CLI** — `curl -fsSL https://cli.norbelys.com/install | sh`, then `norbelys --help`.

## Auth

`Authorization: Bearer <token>`, where the token is either:

- an org-scoped API key `ak_…` (headless / CI — create it in the app), or
- a Clerk OAuth 2.1 access token (interactive agents).

Discovery: `https://norbelys.com/.well-known/oauth-protected-resource` and
`https://norbelys.com/auth.md`. Send a non-default `User-Agent` on scripted REST calls.

## Conventions

- JSON in, JSON out; timestamps are ISO-8601 UTC.
- Cursor pagination: list endpoints take `limit` + `cursor`, return `{ data, hasMore, nextCursor }`.
- Errors: `{ "error": { "type", "code", "message", "hint?", "doc_url?" } }`. Branch on `code`.
- Idempotency: send an `Idempotency-Key` header on any POST.
- IDs are prefixed cuid2 (`con_` person, `prg_` program, …); order lists by `created_at`.
- Every call is scoped to one workspace (Clerk organization).

## A typical run

Create or import people → connect a sender → build a program → enroll an audience → launch →
read analytics. **Every real send waits for a human's approval by default.**

## More

- Docs: https://docs.norbelys.com · llms.txt: https://norbelys.com/llms.txt
- Agent skills: https://norbelys.com/.well-known/agent-skills/index.json
- Developer hub: https://norbelys.com/developers/
