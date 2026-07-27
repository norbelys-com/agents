# Campaigns: senders, programs, steps, variants, enroll, launch, the send door

A campaign is a **program**. A program **owns its cadence**: `steps[]`, each with inline
`variants[]` (the A/B arms). There is no separate steps or variants CRUD — you write the whole
tree through `programs.create` / `programs.update`, and read it back with `?expand[]=steps`.

> This file is the *wire* reference. For what to actually put in those emails — the cadence
> shape, the copy patterns, the merge tags, the pre-launch checklist — read the
> **`norbelys-campaigns`** skill.

## 1. Senders (mailboxes)

A program cannot launch without at least one live sender.

```http
GET  /v1/senders?search=&state[]=active&reputation[]=good
GET  /v1/senders/{id}?expand[]=usage&expand[]=warmup
POST /v1/senders            # connect an SMTP mailbox
PATCH /v1/senders/{id}
POST /v1/senders/bulk       # one change applied to many mailboxes
```

Connecting an SMTP mailbox (`transportMode` is a discriminated union — `smtp` today; managed
Gmail/Microsoft mailboxes are connected through their OAuth flow in the app):

```json
{ "transportMode": "smtp",
  "fromEmail": "ada@mail.acme.com",
  "fromName": "Ada from Acme",
  "smtp": { "host": "smtp.example.com", "port": 465, "secure": true,
            "username": "ada@mail.acme.com", "password": "…" },
  "imap": { "host": "imap.example.com", "port": 993, "secure": true } }
```

Creating or changing credentials fires a **real test send** to verify the mailbox.

Editable knobs that matter (`PATCH`, or `POST /v1/senders/bulk` for many at once):

| Field | Meaning |
|---|---|
| `dailyLimit` | hard ceiling of sends per day for this mailbox |
| `minGapMinutes` | minimum gap between two sends from this mailbox — the mailbox's own pace, and it wins over the program's `sendIntervalMinutes` |
| `replyTo` | where replies land (route a whole fleet to one inbox) |
| `signatureHtml` | HTML signature appended to every send; renders merge tags, so `{{sender.name}}` works |
| `warmup` | warmup config (see the `cold-email-deliverability` skill) |
| `tags` | labels; a campaign's `senderTags` auto-attaches every mailbox carrying any of them |
| `state` | pause/resume this mailbox |

IMAP is what reads replies and warmup mail back. Without it, reply detection (and therefore
stop-on-reply) is blind for that mailbox.

## 2. Create a program

`name` is the only required field. Everything else has a sane default, but the defaults are
**not** what you want for cold outreach — set them deliberately.

```json
{ "name": "Q3 outbound — clinics",
  "kind": "cold_sequence",
  "timezone": "America/Bogota",
  "timezoneSource": "sender",
  "activeDays": [1, 2, 3, 4, 5],
  "windowFrom": "09:00",
  "windowTo": "17:00",
  "sendIntervalMinutes": 5,
  "jitterMinSeconds": 30,
  "jitterMaxSeconds": 90,
  "newPerDay": 40,
  "stopCondition": "reply",
  "autoPauseOnCompanyReply": true,
  "bouncePauseThreshold": 2,
  "spamPauseThreshold": 0.3,
  "trackOpens": true,
  "trackClicks": true,
  "plainTextMode": false,
  "addUnsubscribe": true,
  "variantDistribution": "pattern",
  "senderTags": ["q3-pool"],
  "startDate": null,
  "steps": [ … ] }
```

| Field | What it really controls |
|---|---|
| `newPerDay` | **new leads started per day for the WHOLE campaign, shared across every mailbox** (follow-ups are not counted). `0` = uncapped, flowing at mailbox capacity. Not per mailbox. |
| `sendIntervalMinutes` | minutes between sends from one mailbox; the mailbox's own `minGapMinutes` still wins if it is larger |
| `jitterMin/MaxSeconds` | random extra wait per send so the fleet does not look metronomic |
| `activeDays` | `0`=Sun … `6`=Sat |
| `windowFrom` / `windowTo` | `"HH:MM"` in `timezone` |
| `timezoneSource` | `sender` (the campaign timezone) or `recipient` (each person's, falling back to the campaign's) |
| `stopCondition` | what pulls a lead out: `reply` (the safe default), `click`, `open`, `none`. **`open` and `click` stop on bots and link scanners — use `reply`.** |
| `autoPauseOnCompanyReply` | one reply pauses every lead at that company. Turn it on. |
| `bouncePauseThreshold` / `spamPauseThreshold` | percent thresholds that auto-pause the campaign (`0` disables). 2% and 0.3% are the industry lines. |
| `plainTextMode` | send plain text only — **no HTML part, no open pixel, no link rewriting**. Often the highest-deliverability choice for cold outreach; it also means no open/click numbers. |
| `addUnsubscribe` | RFC 8058 one-click headers + footer, injected last. Keep it `true`. |
| `variantDistribution` | how A/B arms spread with no decided winner: `pattern` (deterministic hash, exact shares) or `random` |
| `senderTags` | dynamic mailbox pool: any sender carrying one of these tags is auto-attached/detached as tags change |
| `startDate` | RFC 3339 first-send instant; `null` = start on launch. Locked once it leaves `draft`. |

Status flow: `draft → active → paused → done`. `pausedReason` tells you *why* it stopped —
`manual`, `bounce_rate`, `spam_rate`, `orphaned_sender`.

## 3. Steps and variants — the cadence

```json
"steps": [
  { "waitDays": 0, "orderIdx": 0, "channel": "email",
    "abMode": "ai_percentage", "abTestPct": 50, "abMinSample": 100,
    "abWinningMetric": "reply",
    "variants": [
      { "label": "A", "weight": 1,
        "content": { "subject": "unanswered calls",
                     "preheader": "how many ring out at peak — and where they go",
                     "text": "Hi,\n\nQuick question about {{ company | default: 'your clinic' }}…",
                     "html": "<p>Hi,</p><p>Quick question about {{ company | default: 'your clinic' }}…</p>" } },
      { "label": "B", "weight": 1, "content": { … } }
    ] },
  { "waitDays": 3, "orderIdx": 1, "variants": [ … ] }
]
```

**Step fields**

| Field | Meaning |
|---|---|
| `waitDays` | days to wait **after the previous step** before this one sends. Step 0 is `0`. Cumulative day = the running sum. |
| `orderIdx` | 0-based position; defaults to array order |
| `channel` | `email` today |
| `abMode` | `manual` · `even` · `ai_percentage` |
| `abTestPct` | percent of leads in the test group while the test holds |
| `abMinSample` | minimum sends before a winner can be declared |
| `abWinningMetric` | `reply` · `positive_reply` · `click` · `open` |

**Variant `content`**

| Field | Notes |
|---|---|
| `subject` | supports merge tags; always give bare tags a `\| default:` |
| `text` | the plain-text body. **Write it in full** — do not let it be a stub of the HTML |
| `html` | the HTML body (omit entirely for a plain-text-only campaign) |
| `preheader` | ≤300 chars inbox preview snippet, separate from the plain-text body |
| `ai` | optional per-recipient AI personalization (below) |

If you omit `text`, it is derived from the rendered HTML. Deriving is fine; a *hand-written stub*
is not — a `text` part that carries 5% of the message is a real deliverability and reply-rate
problem, and one of the clearest differences between campaigns that work and campaigns that do not.

**AI-personalized arms** (`content.ai`) research the recipient at send time and generate a subject
and body for that person:

```json
"content": { "subject": "…", "text": "…",
             "ai": { "prompt": "Mention their city and specialty. Direct tone. Goal: a 15-min call.",
                     "signals": ["company", "person", "website"],
                     "language": "es" } }
```

The written `subject` + a body are **required** even with `ai`: they are the verbatim fallback
whenever generation fails, and the guardrail reference (a generated body may only contain links
the base body already contains).

**Editing the cadence** — `PATCH /v1/programs/{id}` is a sparse upsert:

- an item **with** `id` edits it,
- an item **without** `id` creates it,
- `"archived": true` removes a step or an arm,
- `"archived": false` re-enables a step without rewinding contacts that already progressed.

## 4. Attach senders

```http
POST   /v1/programs/{id}/senders   { "senderId": "snd_…" }   # one per call
GET    /v1/programs/{id}/senders
DELETE /v1/programs/{id}/senders/{relId}
```

Rotating several mailboxes spreads volume and looks organic; each lead sticks with one mailbox for
its whole sequence, so the `From` stays consistent per person. A running campaign refuses to drop
its last live sender — pause it first. Or skip the manual attach entirely and set `senderTags` on
the program.

## 5. Enroll an audience

```json
POST /v1/programs/{id}/enroll
{ "segmentIds": ["seg_…"],
  "groupIds":   ["grp_…"],
  "personIds":  ["con_…"],
  "importIds":  ["imp_…"],
  "mode": "reactive" }
```

- Selectors are a **union**, and all of them are **arrays**.
- `mode`: `snapshot` (default — enroll today's matches and freeze) or `reactive` (also keep the
  campaign in sync with every given segment, enrolling new matches as they appear). Groups are
  static lists, so they are always snapshots.
- `"all": true` is the **explicit** "enroll every active person" — omitting all selectors is an
  error, never an implicit enroll-everyone.
- `importIds` records provenance so the campaign can show where its people came from.
- Suppressed and undeliverable people are excluded automatically.
- Returns `{ enrolled, alreadyEnrolled, suppressed, senderIds[], active, programId }`.

**Enroll never starts sending.** Leads park until launch (or, on an already-active campaign, they
join the running drip).

## 6. Launch and lifecycle

```http
POST /v1/programs/{id}/launch    { "startDate": null }
```

The only `draft → active` path. Requires **≥1 live sender + ≥1 step + ≥1 enrolled lead**;
otherwise `program_not_launchable`. Returns `{ status: "active", warnings[] }` — read the
warnings, they are non-blocking compliance notes.

```http
POST   /v1/programs/{id}/pause     # queued messages still complete
POST   /v1/programs/{id}/resume    # each lead keeps its place
DELETE /v1/programs/{id}           # archive + cancel in-flight runs
POST   /v1/programs/{id}/restore
POST   /v1/programs/{id}/share     # signed, read-only report link, 30 days
```

⚠️ `POST /v1/programs/bulk` appears in the OpenAPI spec (and as the `programs_bulk` MCP tool) but
is **not live yet** — it currently returns a server error. For "pause everything" or "archive all
of these", loop the per-campaign action; the side effects are identical.

Provenance and progress:

```http
GET /v1/programs/{id}?expand[]=steps&expand[]=senders
GET /v1/programs/{id}/audience         # where the people came from, per source
GET /v1/programs/{id}/enrollments      # who is in it and where they sit in the cadence
```

Engagement numbers are **not** on the program body — they come from `/v1/analytics/query`.

## 7. The one send door — `POST /v1/messages`

Every outbound email leaves through here. The only thing that varies is which sender it goes
`from`.

```json
{ "from": "snd_…",                     // a sender id, or any address on a provisioned domain
  "to": "ada@acme.com",
  "subject": "…",
  "html": "…", "text": "…",            // …or: "variantId": "var_…", "data": { … }
  "inReplyTo": "msg_…",                // reply → threads into that conversation
  "sequence": "prg_…",                 // enroll into a paced cadence instead of sending now
  "test": true }                       // one-off, excluded from campaign stats
```

⚠️ **`test: true` is still a real send** to a real inbox. There is no dry-render endpoint — the way
to preview is to test-send to a mailbox you control and read what arrived. Treat every
`POST /v1/messages` as an outward action that needs human confirmation.

## 8. The message log — `GET /v1/messages`

The unified inbound + outbound log, newest first.

- **1-based `page` pagination** (`?page=2`), returns `page` + `total`; `nextCursor` is always
  `null`. This endpoint is the exception to the cursor convention.
- Filters: `direction=inbound` (the unibox), `senderId`, `programId`, `personId`, `threadId`,
  `status`, `classification`, `isRead`, `channel`.
- Failed and bounced rows carry **`failureCode`** — use it to separate content failures from hard
  bounces from abandoned retries. A pile of `failed` that is *not* bounces is a real problem worth
  investigating before you scale.
- `GET /v1/messages/{id}/source` returns the exact bytes that left (final subject, HTML, text,
  tracking and footer applied) — the ground truth for "what did we actually send".
- `PATCH /v1/messages/{id}` triages an inbound reply: mark read, re-classify, assign.
