# Pacing, volume and safety rails

Volume is decided by **mailbox capacity**, never by list size or ambition. Getting this backwards
is how domains get burned.

## Who controls the pace

Three limits stack; the tightest one wins.

| Limit | Where | What it caps |
|---|---|---|
| `dailyLimit` | sender | hard ceiling of sends per day for that mailbox |
| `minGapMinutes` | sender | minimum minutes between two sends from that mailbox |
| `sendIntervalMinutes` | program | minutes between sends from one mailbox for this campaign |
| `newPerDay` | program | **new leads started per day for the WHOLE campaign, shared across all its mailboxes.** Follow-ups do not count. `0` = uncapped |
| `windowFrom` / `windowTo` + `activeDays` + `timezone` | program | when sending is allowed at all |
| `jitterMin/MaxSeconds` | program | random extra wait per send |

The sender's own `minGapMinutes` wins over the program's `sendIntervalMinutes` when it is larger —
the mailbox governs its own rhythm.

**Do the arithmetic before launching.** A mailbox with `dailyLimit: 100` and a 3-minute gap
finishes its 100 sends in about five hours, then stops for the day regardless of how wide the
window is. A wide window is slack, not extra volume — the cap decides.

Fleet capacity = Σ per-mailbox `dailyLimit`. If ten mailboxes are capped at 100, the campaign
cannot exceed ~1,000/day, and a `newPerDay` of 5,000 changes nothing except your expectations.

## Sane starting numbers

| Situation | `dailyLimit` per mailbox | Gap | `newPerDay` |
|---|---|---|---|
| Brand-new mailbox/domain | 10–20, ramping over weeks | 5–6 min | — |
| Warmed mailbox, pilot | 40–60 | 4–6 min | 15–50 for the campaign |
| Warmed fleet, proven message | 100 (a common practical ceiling) | 3–5 min | set from fleet capacity |

Vary the gap across mailboxes (4/5/6 min) instead of setting one number everywhere — a fleet that
sends in perfect lockstep looks like what it is.

**Window:** the recipients' working hours, in the recipients' timezone. `timezoneSource:
"recipient"` evaluates the window per person and falls back to the campaign timezone when a person
has none. Tuesday–Thursday inside a five-hour window is a good pilot default: it concentrates the
sends when replies are most likely and keeps the daily footprint small.

## Ramping a new domain

1. Publish SPF, DKIM and DMARC. One `_dmarc` record.
2. Turn **warmup on and leave it on** — it is not a phase, it is background maintenance.
3. Weeks 1–2: warmup only, no cold sends.
4. Weeks 3–4: 10–20 cold sends/day/mailbox, watching bounce and spam rates.
5. Then increase by ~10–20% per week while the rates stay clean. Any degradation → hold, do not
   push through it.
6. Add mailboxes to grow volume. Do not raise one mailbox past what its provider tolerates.

## Auto-pause rails (set them, always)

| Setting | Value | Why |
|---|---|---|
| `bouncePauseThreshold` | `2` | 2% bounce is the industry line; past it, providers start treating you as a list-buyer |
| `spamPauseThreshold` | `0.3` | 0.3% complaints is the threshold major providers publish |
| `stopCondition` | `"reply"` | `open`/`click` stop on bots and link scanners |
| `autoPauseOnCompanyReply` | `true` | one reply from a company pauses every lead there — no "your colleague already told us no" |
| `addUnsubscribe` | `true` | RFC 8058 one-click headers + footer, injected automatically |

When a campaign auto-pauses, `pausedReason` tells you which breaker tripped (`bounce_rate`,
`spam_rate`, `orphaned_sender`, `manual`) and `pausedMeta` carries the measured rate vs the
threshold. Fix the cause; do not just resume.

## The numbers to watch, daily

| Metric | Healthy | Where |
|---|---|---|
| Bounce rate | < 2% | `deliverability_summary` |
| Spam complaints | < 0.1–0.3% | `deliverability_summary` |
| `failed` (not bounces) | < 1% | `GET /v1/messages?status=failed` → read `failureCode` |
| Human reply rate | > 1.5% | inbound messages, reviewed |
| Reviewed positive reply | > 0.5% | your own reading, not the classifier |
| Contacts in >1 campaign | 0 | segment check before every enroll |

A pile of `failed` that is **not** bounces is an operational fault (content, credentials, abandoned
claims, exhausted retries) — not a copy problem. Diagnose it before touching the message.

## Compliance, briefly

- **One-click unsubscribe (RFC 8058)** is required in practice by the major providers for bulk
  senders. Keep `addUnsubscribe: true`. Honour opt-outs instantly and permanently — suppression is
  enforced at enroll and at send.
- **Identify yourself truthfully.** Real sender name, real reply address, a physical address in the
  footer where the law requires it. No misleading subject lines, no fake `Re:`.
- **B2B vs personal data.** In many jurisdictions a corporate role address sits outside personal
  data rules while a free-mail address (gmail, hotmail) does not — and a mixed list inherits the
  stricter rule. Prioritize corporate domains, keep opt-out one click away, and honour any request
  to stop across *every* sequence, not just the one they replied to.
- **Never buy a list.** Beyond legality, purchased lists are what bounce rates, spam traps and
  domain burns are made of.
- **A stop request from one person stops the company.** Apply reply, unsubscribe, bounce and
  "don't contact us" to all of that organization's contacts, in all campaigns.

## Scaling checklist

Only scale when **all** of these are true:

- [ ] reviewed positive replies exist (not classifier labels — your reading)
- [ ] bounce < 2%, spam < 0.3%, failed < 1%
- [ ] no contact appears in more than one campaign
- [ ] the mailboxes are warmed and none is near its provider's ceiling
- [ ] you know which arm won, and why
- [ ] the next volume step is ≤ ~1.5× the current one

Scale by **adding mailboxes and audience**, not by raising one mailbox's daily limit.
