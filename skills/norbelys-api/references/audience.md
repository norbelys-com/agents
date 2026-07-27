# Audience: fields, people, groups, segments, suppression, verification

The order that saves rework: **fields → people → groups/segments → campaign**. Create the custom
fields *before* the import, because the field `code` is simultaneously the storage key, the merge
tag `{{code}}` and the segment field name. One identifier, three jobs.

## Custom fields — `/v1/fields`

```http
GET  /v1/fields?limit=100
POST /v1/fields   { "label": "Company", "code": "company", "type": "text", "isFilterable": true }
```

- `type` ∈ `text | date | datetime | number | dropdown` (default `text`); `dropdown` needs
  `options[]`.
- `code` is derived from `label` when omitted (lowercase slug, `^[a-z][a-z0-9_]*$`).
- Reserved codes you cannot take: `email`, `telephone`, `firstname`, `lastname`,
  `unsubscribeUrl`.
- Creating fields is idempotent in practice: list first, create only what is missing.

**Fields the verification engine writes for you** on every newly imported address — do not create
these by hand, but *do* segment on them:

| Code | Values |
|---|---|
| `email_sendable` | `yes` / `no` — **this is the deliverability gate you filter on** |
| `email_status` | `safe` / `risky` / `invalid` / `unknown` (usually `unknown`; see below) |
| `email_provider` | `google` / `microsoft` / `zoho` / … |
| `email_free` | free-mail address (gmail, hotmail…) |
| `email_role` | role/shared inbox (`info@`, `ventas@`, `pqrs@`) |
| `email_disposable` | throwaway domain |
| `email_reason`, `email_reason_code` | why the verdict came out that way |

> `email_status: "safe"` requires positively confirming a mailbox, which needs an escalation path
> that is rarely available — so **most good addresses land `unknown` + `email_sendable: yes`**.
> Filter on `email_sendable`, never on `email_status eq safe`.

## People — `/v1/people`

One person:

```http
POST /v1/people
{ "email": "ada@acme.com", "givenName": "Ada", "familyName": "Lovelace",
  "telephone": "+13115552368",
  "customFields": { "company": "Acme", "city": "Bogotá" },
  "source": "import" }
```

Names use Schema.org vocabulary (`givenName`, `familyName`, `telephone`) — the merge tags are
`{{firstname}}`, `{{lastname}}`, `{{telephone}}`.

### Bulk import — `POST /v1/people/bulk` (202)

```json
{ "people": [ { "email": "…", "givenName": "…",
                "customFields": { "company": "…", "city": "…" } } ],
  "groupIds": ["grp_…"],
  "campaignIds": ["prg_…"],
  "importId": "imp_myrun",
  "onConflict": "fill",
  "defaultCountry": "CO" }
```

- **≤ 10,000 people per call** and **≤ ~10 MB of body**. The byte ceiling binds first: chunk at
  **~900 KB** (≈1.5–2k rich rows) and pass the **same `importId`** on every chunk so the stats
  aggregate over the whole upload.
- `onConflict`: **`fill`** (default) fills only empty fields on an existing person and never
  overwrites — a safe re-import/enrichment. `overwrite` lets the uploaded values win. `skip`
  leaves existing people untouched.
- `defaultCountry` (ISO-3166 alpha-2) normalizes national phone numbers to E.164.
- `groupIds` / `campaignIds` (≤50 each) file **every matched person** — new *and* pre-existing —
  into those groups/campaigns. Idempotent.
- Response: `{ importId, created, updated, skipped, rejected, ids[], enrolled, grouped }`.
  - `rejected` = rows dropped for a malformed email. **Not fatal** — the rest of the batch lands.
  - `skipped` = duplicate emails already in your CRM.
  - `ids` = every matched person, so you can enroll or group the full set afterwards.
- Verification runs in the **background** per newly created address: it writes the `email_*`
  fields and auto-suppresses undeliverables before they can ever bounce. Poll it:

  ```http
  GET /v1/people/bulk/{importId}   → sendable / suppressed / pending
  ```

### Reading people

```http
GET /v1/people?limit=50&cursor=…          # newest first
GET /v1/people?q=acme                     # fuzzy search
GET /v1/people?groupId=grp_…              # static group members
GET /v1/people?segmentId=seg_…            # live segment matches — `total` is the segment size
GET /v1/people?filter=<url-encoded rule>  # preview an unsaved segment
GET /v1/people/{id}?expand[]=timeline&expand[]=enrollments&expand[]=groups&expand[]=segments
```

The people list **is** the group/segment member viewer — there is no separate members endpoint.

`GET /v1/people/audience-summary` gives exact totals, lifecycle mix, recent engagement and a
12-week arrival series for the whole workspace, one group or one segment.

### Changing people

```http
PATCH  /v1/people/{id}        # ⚠️ customFields REPLACES the whole bag — send the full set
DELETE /v1/people/{id}        # soft archive
POST   /v1/people/{id}/erase  # GDPR hard delete: scrubs PII, redacts inbound. Irreversible.
```

## Groups vs segments

| | Group | Segment |
|---|---|---|
| Path | `/v1/groups` | `/v1/segments` |
| Membership | **static** — a frozen list | **dynamic** — a saved filter, re-evaluated live |
| Use for | a CSV you imported, a manual list, a snapshot | "everyone who matches X right now" |
| In a campaign | always a snapshot | can be kept in continuous sync (`mode: "reactive"`) |

```http
POST /v1/groups                      { "name": "Q3 list", "description": "…", "color": "#…" }
POST /v1/groups/{id}/members         { "personIds": ["con_…"] }
POST /v1/groups/{id}/members         { "segmentId": "seg_…" }   # snapshot a segment into the group
DELETE /v1/groups/{id}/members/{relId}

POST /v1/segments                    { "name": "…", "definition": { … } }
GET  /v1/people?segmentId=seg_…&limit=1   # check the size BEFORE you enroll it
```

### The AudienceFilter grammar

Used as a segment `definition` and as the `?filter=` query param.

```json
{ "match": "all",
  "conditions": [
    { "field": "categoria",       "op": "eq", "value": "clinic" },
    { "field": "email_sendable",  "op": "eq", "value": "yes" }
  ] }
```

- `match`: `all` (AND) or `any` (OR). Up to **50 conditions**.
- `field` is a reserved field **or** any custom field `code`.

| Reserved field | Kind |
|---|---|
| `email`, `firstname`, `lastname`, `telephone`, `email_domain` | text |
| `status`, `source` | enum |
| `score` | number |
| `created_at`, `last_activity_at` | date |
| `group`, `program` | membership (value = group / program ids) |
| `suppressed` | boolean |

| Kind | Operators |
|---|---|
| text | `eq, neq, contains, not_contains, starts_with, ends_with, in, not_in, exists, not_exists` |
| number | `eq, neq, gt, gte, lt, lte, between, exists, not_exists` |
| date | `before, after, within_days, more_than_days_ago, exists, not_exists` |
| enum | `in, not_in, eq, neq` |
| boolean | `is_true, is_false` |
| membership | `in, not_in` |

Date values are ISO-8601 strings (`"2026-06-20"`) or epoch-ms numbers; `within_days` and
`more_than_days_ago` take a day count.

**Segment recipes that matter:**

```jsonc
// deliverable, corporate, in one vertical — the shape of a sane cold-email audience
{ "match": "all", "conditions": [
  { "field": "email_sendable", "op": "eq",     "value": "yes"   },
  { "field": "email_free",     "op": "eq",     "value": "no"    },
  { "field": "email_role",     "op": "eq",     "value": "no"    },
  { "field": "categoria",      "op": "eq",     "value": "clinic" } ] }

// not already in another campaign (keep one campaign per person)
{ "field": "program", "op": "not_in", "value": ["prg_other"] }
```

## Suppression — `/v1/suppressions`

The never-contact list. An address or a whole domain:

```http
POST /v1/suppressions        { "emailOrDomain": "acme.com", "reason": "…" }
POST /v1/suppressions/bulk   { "emailOrDomain": ["a@x.com", "b@y.com"] }
GET  /v1/suppressions?limit=100
```

Note the field name is `emailOrDomain` — not `email`, not `value`. Suppression is enforced at
enroll **and** at send; unsubscribes, hard bounces and spam complaints add themselves
automatically. A suppressed person cannot be enrolled (`suppression_protected`).

## Verification — `POST /v1/verify`

```json
{ "email": "ada@acme.com" }
```

Returns a `reachability` verdict (`safe` / `risky` / `invalid` / `unknown`), a 0–100 `score`, a
stable `reasonCode` twinned with prose `reason`, a `suggestedCorrection` for likely typos, and the
`syntax` / `mx` / `signals` evidence. It is computed per request — not stored, no id.

Use it for a single address (a form, a one-off check). **For a list, do not loop it** — import via
`/v1/people/bulk` and let the background verifier write the `email_*` fields and auto-suppress.
