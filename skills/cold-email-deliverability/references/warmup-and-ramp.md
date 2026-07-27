# Warmup and ramp

## What warmup actually is

Mailboxes in a network exchange real conversations with each other: messages get opened, replied
to, rescued from spam and marked as wanted. Receivers learn that your domain sends mail people
engage with — *before* you use it on strangers.

It is not a trick and it is not optional on a new domain. Reputation is built by engagement
history; without one, a brand-new domain sending fifty cold emails looks exactly like a spammer's
brand-new domain sending fifty cold emails.

## The rules

1. **Turn warmup on for every sending mailbox and leave it on forever.** It is background
   maintenance, not a phase you graduate from. Campaigns pause; warmup should not.
2. **A new domain waits 2–4 weeks** before its first cold send. There is no shortcut, and buying
   an aged domain does not transfer engagement history.
3. **Ramp by ~10–20% per week** while bounce and complaint rates stay clean.
4. **Any degradation → hold at the previous level.** Never push through a drop; it compounds.
5. **Grow volume by adding mailboxes and domains**, not by raising one mailbox past what its
   provider tolerates.
6. **Warmup and cold sending have separate budgets.** Do not spend warmup capacity on outreach.

## A workable ramp

| Week | Warmup/day | Cold/day per mailbox | Watching |
|---|---|---|---|
| 1 | 5 → 15 | 0 | placement per provider |
| 2 | 15 → 30 | 0 | spam-folder rate trending down |
| 3 | 30 → 40 | 10–20 | bounce < 2%, complaints ~0 |
| 4 | 40 (steady) | 20–35 | reply rate, per-provider placement |
| 5+ | 40 (steady) | +10–20% per week | the same three, weekly |

A practical ceiling for a single well-warmed mailbox on most providers is **50–100 cold sends/day**.
Ten mailboxes at 100 is a thousand a day; one mailbox at a thousand is a burned mailbox.

Model your own numbers: https://norbelys.com/tools/warmup-calculator/

## Settings that matter

| Setting | Sane value | Why |
|---|---|---|
| daily target → daily max | 5 → 40 | start low, let it climb |
| ramp increment | 2/day | gradual is the whole point |
| reply rate | ~0.45 | conversations, not just opens |
| auto-adjust | on | back off automatically when placement degrades |
| language / timezone | match the mailbox's real audience | warmup traffic that looks like your real traffic |

Auto-adjust is the one to leave on: it reduces volume on its own when placement drops, which is
exactly the moment a human would not be watching.

## Reading warmup results

- `warmup_placement` — inbox vs spam for one mailbox.
- `warmup_placement_by_provider` — the same, split by receiving provider. **Read this one.** An
  average of 90% hides "Gmail 98%, Microsoft 40%", and the second number is the one that will kill
  a campaign aimed at corporate Outlook accounts.
- A mailbox landing in spam during warmup is a free warning. Fix it there — pause its cold sends,
  check authentication, lower volume — rather than discovering it mid-campaign.

## Pacing the mailboxes themselves

| Setting | Where | Guidance |
|---|---|---|
| `dailyLimit` | sender | the hard ceiling. 10–20 new, 40–60 warmed, ~100 as a practical maximum |
| `minGapMinutes` | sender | 4–6 minutes; **vary it across mailboxes** (4/5/6) so the fleet is not metronomic |
| `sendIntervalMinutes` | program | 3–5; the mailbox's own gap wins when larger |
| jitter | program | 30–90 s of randomness per send |
| window + active days | program | the recipients' working hours, in their timezone |

Arithmetic worth doing before every launch: `dailyLimit` ÷ gap tells you when the mailbox stops for
the day. A 100-send cap at a 3-minute gap is done in about five hours — the rest of the window is
slack, not extra volume.

## When a mailbox goes bad

1. **Pause its cold sends immediately.** Leave warmup running.
2. Check authentication for that mailbox's domain (SPF/DKIM/DMARC + alignment).
3. Check its bounce and complaint rates in isolation — one bad list can poison one mailbox.
4. Look at per-provider placement: one provider or all of them?
5. Let it warm at reduced volume for 1–2 weeks before returning it to rotation.
6. If the *domain* is the problem, rotate to another sending domain and rebuild the first one
   slowly. Domains recover; they recover slowly.

## Recovery is asymmetric

Reputation is earned in weeks and lost in a day. That asymmetry is the whole argument for pilots,
small daily caps and auto-pause thresholds: the downside of going slow is a slower month, and the
downside of going fast is a domain you cannot use.
