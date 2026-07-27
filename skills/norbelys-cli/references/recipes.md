# CLI recipes

Copy-paste sequences. Every one of them stops short of sending — the launch step is always the
human's.

## Audit a workspace in one minute

```bash
norbelys whoami
norbelys organization pulse --json | jq '.'          # per-campaign contacted/replies/meetings/deals
norbelys senders list --json | jq -r '.data[] | "\(.fromEmail)\t\(.state)\t\(.dailyLimit)"'
norbelys programs list --json | jq -r '.data[] | "\(.id)\t\(.status)\t\(.name)"'
norbelys analytics query --data '{"query":"deliverability_summary"}' --json | jq '.data'
```

Read in this order: is anything sending → from which mailboxes → at what health → with what result.

## Find the problems before touching the copy

```bash
# failures that are NOT bounces = an operational fault, not a copy fault
norbelys messages list --status failed --json | jq -r '.data[].failureCode' | sort | uniq -c

# people enrolled in more than one campaign (the #1 structural defect)
norbelys people list --limit 100 --expand enrollments --json \
  | jq -r '.data[] | select((.enrollments // []) | length > 1) | .email'

# what the inbox actually says — read replies, never trust the classifier alone
norbelys messages list --direction inbound --limit 50 --json \
  | jq -r '.data[] | "\(.receivedAt)\t\(.classification)\t\(.subject)"'
```

## Import a CSV, safely

```bash
# 1. see the mapping without sending anything
norbelys people import leads.csv --dry-run

# 2. fix the columns that auto-mapping got wrong; unmapped ones become custom fields
norbelys people import leads.csv \
  --map "givenName=First Name" --map "familyName=Last Name" --map "company=Company" \
  --group grp_source_list

# 3. watch verification land (it runs in the background and auto-suppresses undeliverables)
norbelys api GET /people/bulk/imp_… --json
```

## Build a pilot audience

```bash
# the fields you will personalize and segment on must exist first
norbelys fields list --json | jq -r '.data[].code'
norbelys fields create --label "Company" --type text

# a deliverable, corporate, single-vertical slice
norbelys segments create \
  --name "Pilot — clinics, deliverable, corporate" \
  --definition.match all \
  --definition.conditions '[
    { "field": "email_sendable", "op": "eq", "value": "yes" },
    { "field": "email_free",     "op": "eq", "value": "no"  },
    { "field": "email_role",     "op": "eq", "value": "no"  },
    { "field": "categoria",      "op": "eq", "value": "clinic" }
  ]'

# ALWAYS look at the number before enrolling it
norbelys people list --segmentId seg_… --limit 1 --json | jq '.total'
```

## Connect a mailbox

No JSON — the nested SMTP/IMAP fields are ordinary flags:

```bash
norbelys senders create --transportMode smtp \
  --fromEmail ada@mail.acme.com --fromName "Ada from Acme" \
  --smtp.host smtp.acme.com --smtp.port 465 --smtp.security ssl \
  --smtp.username ada@mail.acme.com --smtp.password "$SMTP_PASS" \
  --imap.host imap.acme.com --imap.port 993 --imap.security ssl \
  --dailyLimit 40 --minGapMinutes 5 --replyTo ada@acme.com
```

Saving verifies the mailbox with a real test send, so a wrong password fails here, not mid-campaign.

## Create a 4-touch pilot campaign

A cadence is genuinely a list of objects, so keep it in a file and pass `--data @file` — the file
is reviewable, diffable and re-runnable, unlike a giant quoted string:

```bash
norbelys programs create --data @pilot.json
```

```jsonc
// pilot.json
{ "name": "Pilot — clinics",
  "timezone": "America/Bogota", "activeDays": [2,3,4],
  "windowFrom": "09:15", "windowTo": "14:45",
  "sendIntervalMinutes": 5, "jitterMinSeconds": 30, "jitterMaxSeconds": 90,
  "newPerDay": 15,
  "stopCondition": "reply", "autoPauseOnCompanyReply": true,
  "bouncePauseThreshold": 2, "spamPauseThreshold": 0.3,
  "addUnsubscribe": true, "plainTextMode": true,
  "steps": [
    { "waitDays": 0, "abMode": "ai_percentage", "abTestPct": 50, "abMinSample": 100,
      "abWinningMetric": "reply",
      "variants": [
        { "label": "A", "content": { "subject": "unanswered requests",
          "preheader": "what happens to the ones that come in after hours",
          "text": "Hi,\n\nI am writing about how {{ company | default: 'your team' }} handles incoming requests.\n\nWhen the desk is busy or closed, what happens to the calls and messages that go unanswered?\n\n…\n\nDoes it make sense to look at where requests are going unanswered?" } },
        { "label": "B", "content": { "subject": "after hours", "text": "…" } }
      ] },
    { "waitDays": 3, "variants": [ { "label": "A", "content": { "subject": "…", "text": "…" } } ] },
    { "waitDays": 4, "variants": [ { "label": "A", "content": { "subject": "…", "text": "…" } } ] },
    { "waitDays": 7, "variants": [ { "label": "A", "content": { "subject": "closing the loop", "text": "…" } } ] }
  ] }
```

Keep the file in the repo next to the campaign brief: `--data @pilot.json` is re-runnable, and a
copy edit becomes a reviewable diff instead of a re-typed shell string.

Then attach mailboxes and park the audience — still nothing sends:

```bash
norbelys programs senders add prg_… --senderId snd_…
norbelys programs enroll prg_… --segmentIds seg_… --mode snapshot
norbelys programs find prg_… --expand steps --json | jq '.steps[].variants[].content.subject'
```

## Preview every arm before anyone else sees it

```bash
# a real send to YOUR inbox — read it there: subject, preheader, render, footer, unsubscribe
norbelys messages create --from snd_… --to you@yourdomain.com \
  --subject "unanswered requests" --text "Hi, …" --test
```

There is no dry-render endpoint. Test-send is the preview, and it is a real email — so it needs the
same confirmation as any other send.

## The guarded launch

```bash
norbelys programs find prg_… --expand steps --expand senders --json   # read it back one last time
norbelys people list --segmentId seg_… --limit 1 --json | jq '.total' # say the number out loud

# ── stop here. Show the copy and the number to the human. Only they run the next line. ──
norbelys programs launch prg_…
```

## Report

```bash
norbelys analytics query --query program_funnel       --params.program prg_… --json
norbelys analytics query --query variant_performance  --params.program prg_… --json
norbelys analytics query --query sender_breakdown     --params.program prg_… --json
norbelys programs share prg_…      # signed, read-only report link for a client (30 days)
```

Quote human, per-message-deduplicated numbers, and say which kind they are. Opens are a
diagnostic; replies are the result.

## Emergency: stop everything

```bash
norbelys programs list --json | jq -r '.data[] | select(.status=="active") | .id'
norbelys programs bulk --ids prg_a,prg_b --action pause
```

One bulk call, one confirmation, instead of one per campaign. Queued messages still complete —
pausing stops new sends, it does not recall mail already in flight.

## CI

```yaml
env:
  NORBELYS_API_KEY: ${{ secrets.NORBELYS_API_KEY }}
```

```bash
norbelys people import "$CSV" --group "$GROUP_ID" --json
```

`CI=1` (set automatically by most runners) disables prompts and update notices. Never put `--yes`
on a launch in CI.
