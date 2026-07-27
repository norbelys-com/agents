---
name: norbelys-cli
description: Use the `norbelys` CLI — the whole Norbelys API from a terminal. Install (curl | sh), sign in with browser OAuth or an ak_ API key, run the generated command tree (people, programs, senders, segments, analytics), import CSVs, script with --json, and use `norbelys api` as the raw escape hatch. TRIGGER when an agent has a shell and needs to drive Norbelys, when the user mentions the norbelys CLI, cli.norbelys.com, `norbelys login/whoami/import`, or wants outreach scripted from the terminal or CI.
metadata:
  version: 1.0.0
---

# Norbelys CLI

`norbelys` puts the entire workspace in a terminal. Every command is **generated from the same
API definitions the product uses**, so it cannot drift from the platform: same fields, same
validation, same limits, same safety rails.

**If you are an agent with shell access, prefer the CLI over raw HTTP.** Inputs are validated
locally before a request leaves, output is either a readable table or clean JSON, destructive
actions confirm first, and the auth is already attached.

REST semantics behind every command → the **`norbelys-api`** skill. What to actually put in a
campaign → **`norbelys-campaigns`**.

## 1. Install

```bash
curl -fsSL https://cli.norbelys.com/install | sh
```

Downloads one self-contained JS bundle, drops a `norbelys` launcher in `~/.norbelys/bin` and adds
it to `PATH`. It runs on **Bun or Node**; if you have neither, the installer sets Bun up.
`NORBELYS_INSTALL` overrides the location. Open a new shell (or run the `export PATH=…` line it
prints), then:

```bash
norbelys version
```

`norbelys upgrade` re-runs the installer. The CLI checks for a newer version at most once a day and
notes it on **stderr** — silenced by `--json`, `CI=1` or `NORBELYS_NO_UPDATE_CHECK=1`.

## 2. Sign in

| Method | For | Command |
|---|---|---|
| Browser OAuth 2.1 + PKCE | a human on a laptop | `norbelys login` |
| Org-scoped API key | CI, servers, agents | `norbelys login --api-key ak_…` |
| Environment variable | ephemeral jobs | `export NORBELYS_API_KEY=ak_…` |

```bash
norbelys login          # opens the browser; approve and pick the organization
norbelys whoami         # active org + auth method + profile
norbelys logout         # revokes and deletes the stored credential
```

- Browser sessions last ~24 h and **refresh automatically**; API keys never expire.
- Credentials live in `~/.config/norbelys/config.json`, mode `0600`, one profile per workspace.
  `NORBELYS_PROFILE` switches profiles; `NORBELYS_CONFIG_DIR` relocates the file.
- `NORBELYS_API_KEY` / `NORBELYS_TOKEN` short-circuit login entirely — the right way to run in CI.
- On the OAuth consent screen the user **must pick an organization**. If they don't, every command
  fails with "no active organization" — re-run `norbelys login`.

## 3. How commands work

```
norbelys <resource> <verb> [id] [--flags]
```

Nested API paths become nested commands (`norbelys programs senders add`). `--help` works at every
level.

```bash
norbelys --help
norbelys people --help
norbelys programs senders --help
```

- **Positional argument = path parameter:** `norbelys people find con_…`
- **Flags = body/query fields**, named exactly as the API names them (`--givenName`, `--status`).
- **Nested fields are flags too** — `--<field>.<sub>`, no JSON:

  ```bash
  norbelys senders create --transportMode smtp \
    --fromEmail ada@mail.acme.com --fromName "Ada from Acme" \
    --smtp.host smtp.acme.com --smtp.port 465 --smtp.security ssl --smtp.password "$SMTP_PASS"

  norbelys analytics query --query program_funnel --params.program prg_…
  norbelys segments create --name "Founders" --definition.match all \
    --definition.conditions '[{"field":"email_sendable","op":"eq","value":"yes"}]'
  ```

  `--help` lists every nested flag, so you never have to guess the shape.
- **Open key/value bags take pairs:** `--customFields "company=Acme,city=Bogotá"` (JSON also works).
- **`--data`** is the escape hatch for a whole body: inline `'{…}'`, **`@file.json`**, or `-` for
  stdin. Individual flags win over `--data` per field, so you can keep a base body in a file and
  override one value on the command line.
- **`norbelys api <METHOD> <path>`** calls any endpoint directly with your auth attached:
  `norbelys api GET /organization`, `norbelys api POST /analytics/query --data @query.json`.

### The one flag gotcha

🔴 **Arrays are comma-separated, not repeated.** An array field (`--status`, `--expand`,
`--telephones`, `--segmentIds`) takes `--flag a,b` or `--flag '["a","b"]'`. Repeating the flag
(`--expand a --expand b`) keeps only the last value.

Reach for raw JSON only where the shape genuinely is a list of objects — a program's `steps[]`, a
segment's `conditions[]`. Everything else has a flag.

### What you can reach

| Group | Commands |
|---|---|
| People | `people list/find/create/update/archive/import` |
| Campaigns | `programs list/find/create/update/launch/pause/resume/enroll`, `programs senders add/list/remove` |
| Audience | `segments …`, `groups …`, `fields …`, `suppressions …` |
| Senders | `senders list/find/create/update/bulk` |
| Deliverability | `domains …`, `verify email` |
| Messages | `messages list/find/create` |
| Insight | `analytics query`, `organization pulse/usage/find` |
| Account | `login`, `logout`, `whoami`, `version`, `upgrade`, `api` |

## 4. Output and scripting

Human tables by default; `--json` puts raw JSON on **stdout** while everything else — prompts,
spinners, notices — goes to **stderr**. Pipelines stay clean:

```bash
norbelys people list --limit 100 --json | jq -r '.data[].email'
norbelys analytics query --data '{"query":"program_funnel","params":{"program":"prg_…"}}' --json
```

## 5. Safety rails

Destructive and outward-facing commands — every `DELETE`/`archive`, `messages create`,
`programs launch`, `programs resume` — **confirm before running**, and **fail closed** when
non-interactive without `--yes`.

```bash
norbelys people archive con_… --yes      # explicit consent, scriptable
norbelys programs launch prg_…           # prompts — this starts real mail
```

**As an agent: never pass `--yes` to `programs launch`, `programs resume` or `messages create`
without the human explicitly asking for that send, in that message.** `messages create --test` is
still a real email to a real inbox.

## 6. CSV import

```bash
norbelys people import leads.csv --dry-run
norbelys people import leads.csv \
  --map "givenName=First Name" --map "company=Empresa" \
  --group grp_… --campaign prg_…
```

- Auto-maps common headers; `--map "field=Header"` fixes the rest.
- Unmapped columns become **custom fields** (or drop them with `--skip-unmapped`).
- `--dry-run` prints the mapping without sending anything — **always run it first**.
- Uploads in chunks under the API's body limit, threading one import id, so the verify stats cover
  the whole file.
- `--group` / `--campaign` file every imported person (new and pre-existing) into that list or
  campaign. A campaign in `draft` holds them until launch.

## 7. Environment reference

| Variable | Effect |
|---|---|
| `NORBELYS_API_KEY` / `NORBELYS_TOKEN` | bearer to use; skips stored login |
| `NORBELYS_PROFILE` | which stored profile (workspace) to use |
| `NORBELYS_CONFIG_DIR` | where the config lives |
| `NORBELYS_NO_UPDATE_CHECK` | silence the update notice |
| `CI` | implies non-interactive: no prompts, no update notice |

Origin overrides (`NORBELYS_API_ORIGIN`, `NORBELYS_CLI_ORIGIN`) are honoured **only** for
`https://*.norbelys.com` and ignored otherwise — a hostile environment variable cannot redirect
your bearer or the upgrade download somewhere else.

## 8. Recipes

`references/recipes.md` has copy-paste sequences: audit a workspace, import + segment + build a
pilot campaign, pull a report, and the guarded launch flow.
