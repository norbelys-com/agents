---
name: norbelys-api
description: Drive the Norbelys cold-email platform from code — REST API (api.norbelys.com/v1), MCP server or CLI. Covers auth (ak_ key / OAuth), conventions (ids, cursor vs page pagination, expand, errors, idempotency), and every resource: people + bulk import, custom fields, groups, segments (the AudienceFilter grammar), senders, campaigns (programs → steps → variants), the one send door, verification, suppression, DMARC domains and the analytics catalog. TRIGGER when the user mentions Norbelys, api.norbelys.com, the MCP tools (people_bulkCreate, programs_launch…), the `norbelys` CLI, or wants to script imports, audiences, campaigns or reporting.
metadata:
  version: 2.0.0
---

# Norbelys API

Norbelys is a cold-email platform: you send from **your own mailboxes**, warmup and DMARC
monitoring are built in, and analytics count **only real-human engagement**. Everything the
product does is the public API — the dashboard, the CLI, the MCP server and the AI operator all
call the same `/v1`.

This skill is the operator's cheat sheet. Depth lives in `references/`:

| File | Read it when |
|---|---|
| `references/auth.md` | wiring credentials, OAuth, CI, "no active organization" |
| `references/audience.md` | fields, people, bulk import, groups, segments, suppression, verify |
| `references/campaigns.md` | programs, steps, variants, senders, enroll, launch, the send door |
| `references/analytics.md` | the analytics query catalog, DMARC domains, the workspace pulse |

Related skills: **`norbelys-campaigns`** (how to write a campaign that actually gets replies),
**`norbelys-cli`** (terminal), **`norbelys-mcp`** (MCP clients),
**`cold-email-deliverability`** (SPF/DKIM/DMARC/warmup before you send).

## 1. Three doors, one credential

| Door | Endpoint | Use it when |
|---|---|---|
| **CLI** | `curl -fsSL https://cli.norbelys.com/install \| sh` | you have a shell — **prefer this**; input is validated locally, output is a table or `--json` |
| **MCP** | `https://mcp.norbelys.com/mcp` (Streamable HTTP, ~82 tools) | you are an MCP host (Claude, Cursor) |
| **REST** | `https://api.norbelys.com/v1` | everything else; OpenAPI 3.1 at `https://api.norbelys.com/openapi.json` |

All three carry `Authorization: Bearer <token>` and hit the same endpoints with the same
validation, limits and safety rails. The MCP server and the CLI are thin generated wrappers over
`/v1` — they hold no logic of their own and cannot drift from it.

```bash
curl https://api.norbelys.com/v1/people?limit=5 \
  -H "Authorization: Bearer ak_XXXX" -A "my-agent/1.0"
```

🔴 **User-Agent gotcha:** the zone's bot protection blocks `Python-urllib/*` with a `403`
(Cloudflare error 1010). Send any other UA — `curl`, `python-requests`, `node`, `axios` and
browsers all pass. This is the #1 cause of a script that "randomly" 403s.

## 2. Auth in one paragraph

The token is either an **org-scoped API key `ak_…`** (headless, CI, never expires — create it in
the dashboard under Settings → API keys) or a **Clerk OAuth 2.1 access token** (interactive
agents; ~24 h, refreshable). **The token *is* the workspace boundary** — there is no `org`
parameter on any endpoint, so a cross-tenant call is not expressible. Discovery:
`https://norbelys.com/.well-known/oauth-protected-resource` and `https://norbelys.com/auth.md`.
Full flows, scopes and failure modes → `references/auth.md`.

## 3. Conventions (they hold everywhere)

- **IDs** are prefixed cuid2 and **not time-sortable**: `con_` person · `grp_` group ·
  `seg_` segment · `fld_` field · `prg_` program · `snd_` sender · `var_` variant · `imp_` import.
  Order by `created_at` / `occurred_at`, never by id.
- **Pagination** is cursor-based: send `?limit=` (1–100, default 50) + `?cursor=`; you get
  `{ data, hasMore, nextCursor, total?, object: "list" }`. Drive "next" off `hasMore`.
  ⚠️ **`GET /v1/messages` is the exception** — it is 1-based **page** pagination (`?page=`) and
  returns `page` + `total`, with `nextCursor` always `null`.
- **Expansions instead of sub-resources:** `?expand[]=x&expand[]=y` inlines related data
  (`programs.find?expand[]=steps`, `people.find?expand[]=timeline|enrollments|groups|segments`).
  There are very few sub-resource GETs — expand instead.
- **Errors** use a Stripe-style envelope; branch on `code`, never on `message` (§6).
- **Idempotency:** send an `Idempotency-Key` header on any POST — a retry with the same key
  returns the first result instead of doing the work twice.
- **Five patterns:** resource (`GET/POST /x`, `GET/PATCH/DELETE /x/{id}`), relationship
  (`/x/{id}/y`), view (list + `expand`), action (`POST /x/{id}/{verb}`), job (async + poll).
- **Nothing used is destroyed.** `DELETE` soft-archives (`archivedAt`) and is reversible with
  `restore`; the single true hard delete is `POST /v1/people/{id}/erase` (GDPR).
- **Timestamps** are RFC 3339 UTC strings. JSON in, JSON out.

## 4. The resource map

| Resource | Path | What it is |
|---|---|---|
| Fields | `/v1/fields` | the custom-field vocabulary; a field's `code` is the storage key **and** the merge tag `{{code}}` **and** the segment field name |
| People | `/v1/people`, `/v1/people/bulk` | your CRM leads; bulk import up to 10,000 inline per call |
| Groups | `/v1/groups` | static lists (frozen membership) |
| Segments | `/v1/segments` | saved dynamic filters, re-evaluated live |
| Suppressions | `/v1/suppressions` | the never-contact list (`emailOrDomain`) |
| Senders | `/v1/senders` | mailboxes you send from, with their limits, warmup and reputation |
| Programs | `/v1/programs` | campaigns; a program **owns** its cadence (`steps[]` → `variants[]`) |
| Messages | `/v1/messages` | the ONE send door + the unified inbound/outbound log |
| Verify | `/v1/verify` | one synchronous deliverability check on one address |
| Domains | `/v1/domains` | DMARC monitoring for a domain you own |
| Analytics | `/v1/analytics/query` | every number, by named query |
| Organization | `/v1/organization`, `/v1/organization/pulse` | who am I · the one-call workspace briefing |

## 5. The golden path

Ten calls, in order. The exact payloads are in the references.

```bash
# 0. who am I  (always start here — proves the token and names the workspace)
GET  /v1/organization

# 1. the vocabulary you will personalize and segment by
POST /v1/fields                 { "label": "Company", "type": "text" }        # → code "company"

# 2. the audience (chunk by BYTES, ~900 KB, one importId across chunks)
POST /v1/people/bulk            { "people": [...], "groupIds": ["grp_…"], "onConflict": "fill" }
GET  /v1/people/bulk/{importId}                                   # verify stats as they land

# 3. a live slice of it
POST /v1/segments               { "name": "…", "definition": { "match": "all", "conditions": [...] } }
GET  /v1/people?segmentId=seg_…&limit=1                           # `total` = the segment size

# 4. the campaign, cadence included
POST /v1/programs               { "name": "…", "steps": [ { "waitDays": 0, "variants": [...] } ] }
POST /v1/programs/{id}/senders  { "senderId": "snd_…" }           # ≥1 required to launch
POST /v1/programs/{id}/enroll   { "segmentIds": ["seg_…"], "mode": "reactive" }

# 5. proof before the world sees it
POST /v1/messages               { "from": "snd_…", "to": "you@yours.com", "subject": "…", "test": true }

# 6. go live — real mail to real people
POST /v1/programs/{id}/launch

# 7. read results (never off the program body)
POST /v1/analytics/query        { "query": "program_funnel", "params": { "program": "prg_…" } }
```

**Enroll never sends.** It parks leads until `launch`, which is the only `draft → active` path and
requires ≥1 live sender, ≥1 step and ≥1 enrolled lead.

## 6. Errors

```json
{ "error": { "type": "invalid_request_error", "code": "invalid_param",
             "message": "…", "param": "steps.0.variants.0.content.subject" } }
```

Canonical `code` values — the stable contract:

`invalid_param` · `missing_param` · `invalid_expand` · `duplicate_email` · `already_exists` ·
`unauthorized` · `forbidden` · `mailbox_already_connected` · `suppression_protected` ·
`program_not_launchable` · `database_unavailable` · `rate_limited` · `idempotency_key_reuse` ·
`idempotency_in_progress`

Handling: `rate_limited` / `database_unavailable` are transient → back off and retry;
`program_not_launchable` → you are missing a sender, a step or a lead; `invalid_param` → read
`param`, fix, do not retry unchanged; `unauthorized` on OAuth → re-authenticate, and check the
token actually carries an organization.

## 7. Gotchas that cost real time

1. **`Python-urllib` UA → 403.** Set any other User-Agent (§1).
2. **Bulk is capped by BYTES, not rows.** 10,000 rows is the schema maximum but the body ceiling
   is ~10 MB; rich records hit it around 1.5–2k rows. Chunk at ~900 KB and thread one `importId`
   so the stats cover the whole upload.
3. **A malformed email is `rejected`, not fatal** — in bulk only. Single `POST /v1/people`
   validates strictly and 400s.
4. **"Deliverable" is `email_sendable = yes`, not `email_status = safe`.** SMTP probing is
   impossible from the edge, so most good addresses land `unknown` + `sendable: yes`.
   A segment on `email_status eq safe` returns almost nobody.
5. **Re-import enriches by default** (`onConflict: "fill"`) — it fills empty fields only and never
   clobbers existing values. Use `overwrite` deliberately.
6. **`PATCH /v1/people/{id}` replaces the whole `customFields` bag.** Send the full set.
7. **A bare `{{tag}}` with no `| default:` is a hard render error and that email is SKIPPED** —
   not sent with a blank. Give every tag a default. See `norbelys-campaigns`.
8. **`newPerDay` is the whole campaign's daily budget, shared across mailboxes** (0 = uncapped,
   flowing at mailbox capacity). It is not per mailbox.
9. **Messages list paginates by `page`, not `cursor`** (§3).
10. **These are real people.** Build as `draft`, preview with `test: true`, keep
    `addUnsubscribe: true`, and never `launch` without explicit human confirmation.
