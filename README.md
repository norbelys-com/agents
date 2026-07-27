# Norbelys — agent kit

Agent skills for **[Norbelys](https://norbelys.com)** — cold email from your own mailboxes, with
mailbox warmup, DMARC monitoring and honest analytics (only real-human engagement is counted).

Install them and your AI assistant knows how to drive Norbelys — and how to run outbound that
actually gets replies. Documentation only: **no source code, no secrets.**

## Install

```sh
npx skills add norbelys-com/agents
```

The skills land in your agent's own directory (`.claude/skills/`, `.agents/skills/`, …). Works with
Claude Code, Cursor, Codex, Copilot, Windsurf and 70+ other agents.

| | |
|---|---|
| See what's in here first | `npx skills add norbelys-com/agents --list` |
| Install one skill | `npx skills add norbelys-com/agents --skill norbelys-campaigns` |
| Everything, no prompts | `npx skills add norbelys-com/agents --all -y` |
| Every project on this machine | `npx skills add norbelys-com/agents -g` |

Prefer to do it by hand? Every file is plain Markdown — copy `skills/` wherever your agent reads
skills from. Cursor users can also drop in [`.cursorrules`](./.cursorrules).

## The skills

| Skill | What it covers |
|---|---|
| [`norbelys-api`](./skills/norbelys-api/SKILL.md) | auth, conventions, every resource, bulk import, the audience filter grammar, campaigns, the send door, analytics |
| [`norbelys-cli`](./skills/norbelys-cli/SKILL.md) | install, sign in, the command tree, CSV import, scripting recipes |
| [`norbelys-mcp`](./skills/norbelys-mcp/SKILL.md) | connecting as an MCP client: the ~82 tools, annotations, sessions |
| [`norbelys-campaigns`](./skills/norbelys-campaigns/SKILL.md) | building a campaign that works: audience, cadence, merge tags, A/B, the pre-launch gate — with an audited case study of what won and what failed |
| [`cold-email-writing`](./skills/cold-email-writing/SKILL.md) | the craft: 12 types of cold email, subject lines, sequences, breakups, worked examples in English and Spanish |
| [`cold-email-deliverability`](./skills/cold-email-deliverability/SKILL.md) | SPF/DKIM/DMARC, warmup and ramp, list hygiene, bounce and complaint limits, diagnosing spam |

Each keeps its depth in `references/`, so your agent loads only what the task needs.
[`AGENTS.md`](./AGENTS.md) is the operating manual they all hang off.

## Connect Norbelys

Three doors, one credential (`Authorization: Bearer <token>` — an org API key `ak_…` or a Clerk
OAuth token):

| | | |
|---|---|---|
| **CLI** | `curl -fsSL https://cli.norbelys.com/install \| sh` | then `norbelys login` |
| **MCP** | `https://mcp.norbelys.com/mcp` | Streamable HTTP · [server card](https://norbelys.com/.well-known/mcp/server-card.json) |
| **REST** | `https://api.norbelys.com/v1` | [OpenAPI 3.1](https://api.norbelys.com/openapi.json) |

A typical run: import people → connect a sender → build a campaign → enroll an audience →
test-send → **ask the human** → launch → read replies. **Every real send waits for a human's
approval by default.**

Auth details: [`/auth.md`](https://norbelys.com/auth.md) ·
[`/.well-known/oauth-protected-resource`](https://norbelys.com/.well-known/oauth-protected-resource)

## Links

- Product — https://norbelys.com · Docs — https://docs.norbelys.com
- Developer hub — https://norbelys.com/developers/
- Free deliverability tools — https://norbelys.com/tools/
- Skills, served live — https://norbelys.com/.well-known/agent-skills/index.json

## Maintenance

Maintained by automation — commits come from the **`norbe-ci`** account, enforced by a ruleset and
a local hook (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). It mirrors the kit generated inside the
Norbelys monorepo.

## License

MIT — see [`LICENSE`](./LICENSE).
