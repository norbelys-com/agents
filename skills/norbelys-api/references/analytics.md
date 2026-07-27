# Analytics, DMARC domains, and the workspace pulse

## One door: `POST /v1/analytics/query`

Engagement numbers never ride on a resource body. You ask for a **named query**:

```json
{ "query": "program_funnel",
  "params": { "program": "prg_…", "from": "2026-06-01", "to": "2026-06-30" } }
```

Response: `{ "data": [ { …flat row… } ], "rows": n }`. Row shapes are query-specific; every row is
a flat object of column → value.

### The catalog

| Query | Returns | Key params |
|---|---|---|
| `program_funnel` | the engagement funnel (sent → delivered → opened → replied), one row | `program` (omit for the whole account) |
| `program_funnels` | the same funnel per campaign, one row each | — |
| `variant_performance` | A/B arm performance per step | `program` |
| `sender_breakdown` | per-mailbox breakdown inside one campaign | `program` |
| `sender_health` | mailbox deliverability rollup (7 d) | `sender` |
| `deliverability_summary` | account headline: totals + hard/soft/spam/unsub rates | window |
| `inbox_providers` | outcomes split by the **recipient's** provider (Gmail/Microsoft/Yahoo…) | — |
| `provider_breakdown` | outcomes split by the **sending** transport | — |
| `activity_feed` | account-wide event feed (sent/open/click/reply/bounce) | filter/search/page |
| `message_events` | every event for one outbound message | `activity` |
| `contact_events` | one person's engagement history | `person` |
| `events_timeseries` | event counts bucketed by time | — |
| `open_quality_timeseries` | daily opens split human vs machine | `program` / `sender` |
| `engagement_heatmap` | engagement density by weekday × hour (best send time) | — |
| `clicks_by_country` | real click engagement by recipient country | — |
| `spam_placement` | graded spam-placement verdict per sender | — |
| `warmup_placement` | inbox-vs-spam placement for one mailbox | `sender` |
| `warmup_placement_by_provider` | the same, split by receiving provider | `sender` |
| `dmarc_summary` | DMARC pass/fail rollup | `domain` |
| `dmarc_sources` | DMARC failure sources (IPs/services) | `domain` |
| `dmarc_reports` | ingested aggregate reports, one row per receiver report | `domain` (optional) |
| `dmarc_receivers` | reporters rolled up (report count, volume, pass/fail) | `domain` (optional) |
| `dmarc_geo` | DMARC volume by source-network country | `domain` (optional) |
| `delivery_authentication` | sent vs DMARC-reported (passed/quarantined/rejected) per domain | — |
| `agent_trace` | the AI operator's per-turn action trace | `thread` (optional) |

## Reading the numbers honestly

Norbelys separates **raw** counters from **human** counters. Apple Mail Privacy Protection,
corporate link scanners and security appliances fetch pixels and follow links; those fetches are
real HTTP but they are not people. Machine verdicts are demoted, and repeated fetches of the same
message are deduplicated per message.

Consequences you must respect when reporting:

- **Opens are the weakest signal in the stack.** A high open rate on a bad campaign is the most
  common way to be wrong for a month. Two campaigns can show 23% and 19% "opens" and both produce
  the same zero replies.
- **Compare like with like.** A raw click counter and a human, per-message-deduplicated counter
  can differ by an order of magnitude on the same campaign. Always say which one you are quoting.
- **Optimize for, in order:** reviewed human reply → positive reply → meeting → deal. Opens and
  clicks are diagnostics (did it arrive, did the link work), not goals.
- A campaign that shows **`failed` messages that are not bounces** has an operational problem —
  read `failureCode` on `GET /v1/messages` before you conclude anything about copy.

## The workspace pulse

```http
GET /v1/organization           # who am I: workspace, plan
GET /v1/organization/pulse     # the one-call briefing
GET /v1/organization/usage     # plan usage
GET /v1/organization/features  # feature flags for this workspace
```

`pulse` is the right first read for "how are we doing" — per campaign it carries `contacted`,
`delivered`, `positiveReplies`, `meetings`, `unsubscribes`, plus deduplicated CRM deals
(`dealsCreated`, `dealsWon`, `dealsLost`). One call instead of a fan-out of funnels.

## DMARC domains — `/v1/domains`

Norbelys monitors domains you own: it ingests the aggregate reports receivers send and turns them
into a readable picture of who is sending as your domain.

```http
POST /v1/domains        { "name": "acme.com" }
GET  /v1/domains/{id}                       # → monitoring.recordToPublish = the _dmarc TXT to add
GET  /v1/domains?limit=50
POST /v1/domains/{id}/share                 # signed read-only report link
DELETE /v1/domains/{id}
```

Flow: create the domain → publish the returned `_dmarc` TXT record at your DNS provider → reports
start arriving within a day or two → read them with the `dmarc_*` analytics queries.

⚠️ **One `_dmarc` record per domain.** Two TXT records at `_dmarc` make the policy invalid — if you
edit an existing record, verify you did not leave a duplicate behind. This is the single most
common DMARC misconfiguration.

For what the policies mean and how to move `none → quarantine → reject` safely, see the
`cold-email-deliverability` skill.
