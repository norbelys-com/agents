# Norbelys — agent kit

The public, agent-facing kit for **[Norbelys](https://norbelys.com)** — cold email from your
own mailboxes, with mailbox warmup, DMARC monitoring and honest analytics (only real-human
engagement is counted).

It exists so AI coding assistants and autonomous agents can discover **how to use Norbelys** —
the REST API, the MCP server and the CLI — without guessing. Everything here is documentation
and configuration only. **No source code, no secrets.**

## Quick start for agents

Three interfaces, one credential model (`Authorization: Bearer <token>`):

| Interface | Endpoint | Notes |
|---|---|---|
| REST API | `https://api.norbelys.com/v1` | OpenAPI 3.1 → `https://api.norbelys.com/openapi.json` |
| MCP server | `https://mcp.norbelys.com/mcp` | Streamable HTTP · [server card](https://norbelys.com/.well-known/mcp/server-card.json) |
| CLI | `curl -fsSL https://cli.norbelys.com/install \| sh` | then `norbelys --help` |

**Auth** — an org-scoped API key (`ak_…`, headless / CI) or a Clerk OAuth 2.1 access token
(interactive agents). Discovery: [`/.well-known/oauth-protected-resource`](https://norbelys.com/.well-known/oauth-protected-resource)
and [`/auth.md`](https://norbelys.com/auth.md).

**A typical run** — create or import people → connect a sender → build a program → enroll an
audience → launch → read analytics. **Every real send waits for a human's approval by default.**

## What's in here

- **[`AGENTS.md`](./AGENTS.md)** — how agents should call Norbelys (interfaces, auth, conventions,
  when to use it).
- **[`.cursorrules`](./.cursorrules)** / **[`.cursor/rules/`](./.cursor/rules)** — Cursor rules.
- **[`skills/`](./skills)** — agent skills (also served at
  [`/.well-known/agent-skills/`](https://norbelys.com/.well-known/agent-skills/index.json)):
  - [`norbelys-api`](./skills/norbelys-api/SKILL.md) — call the API / MCP server.
  - [`cold-email-deliverability`](./skills/cold-email-deliverability/SKILL.md) — SPF/DKIM/DMARC,
    warmup and pre-send checks.

## Links

- Product — https://norbelys.com
- Docs — https://docs.norbelys.com
- Developer hub — https://norbelys.com/developers/
- REST API — https://api.norbelys.com/v1 · OpenAPI — https://api.norbelys.com/openapi.json
- MCP server — https://mcp.norbelys.com/mcp
- Agent authentication — https://norbelys.com/auth.md

## Maintenance

This repository is maintained by automation only — commits come from the **`norbe-ci`** account,
enforced by a ruleset and a local hook (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). It mirrors
the kit generated inside the Norbelys monorepo, where it lives as a git submodule.

## License

MIT — see [`LICENSE`](./LICENSE).
