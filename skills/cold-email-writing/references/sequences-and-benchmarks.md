# Sequences, cadence and 2026 benchmarks

## How many emails

**3–5 total (the first plus 2–4 follow-ups).**

- **~55% of replies come from follow-ups**, not the first email — and roughly half of senders never
  send a second one.
- 4–7-touch campaigns reach ~27% reply rates versus ~9% for 1–3-touch campaigns in large datasets;
  two or three follow-ups alone can produce ~42% of all replies.
- Past the fourth follow-up, response rates fall sharply and spam complaints climb.

Resolution: **cap at 4 follow-ups for a new sequence.** Extend to 6–7 touches only once the message
is proven — a long arc multiplies whatever you have, including a failure.

## Cadence

Gaps grow. Early touches ride the memory of the first; later ones need distance so they don't read
as pressure.

| Touch | Day | `waitDays` | Job |
|---|---|---|---|
| 0 | 0 | 0 | the opening problem — maximum personalization investment |
| 1 | 3 | 3 | a second symptom (waiting ~3 days lifts response up to ~31% vs same-day) |
| 2 | 7 | 4 | the scenario / how it works |
| 3 | 14 | 7 | proof, or a new value piece |
| 4 | 21–28 | 7–14 | breakup |

The proven long arc: `0, 2, 3, 4, 7, 10, 13` — seven touches over 39 days, one angle each. See
`the-campaign-that-paid.md`.

**Best days:** Tuesday–Thursday (Thursday peaks). **Best times:** 9–11 or 13–15 in the *recipient's*
local time. **Avoid** Monday mornings and Friday afternoons.

## Angle rotation

**One new value proposition per email.** That single constraint forces genuinely different angles
and kills "just following up" — the message that teaches readers to ignore the thread.

| Email | Angle | Reader's unspoken question |
|---|---|---|
| 0 | problem + what you do | who is this and is it about me? |
| 1 | a second symptom — a cost they already pay | is this real for us? |
| 2 | how it works / the edge case they'd object with | but what about…? |
| 3 | proof from someone like them (evidenced only) | has anyone like us done it? |
| 4 | the cost they hadn't counted, or the team angle | what does it change internally? |
| 5 | risk reversal — pilot, no migration, price | what if it doesn't work here? |
| 6 | breakup | are we done? |

Stop the sequence on reply — always. Stopping on *open* or *click* stops on bots and link scanners.

## The breakup

The highest-reply message in most sequences: reported **10–15% response rates** on cold prospects,
because it removes all pressure and closes the loop. Structure: acknowledge the silence → validate
that it may not be a priority → state this is the last one → leave one door open, or one last piece
of value. Three variants worth writing (clean close, 1-2-3, loss frame) are in `email-types.md` §11.

Then actually stop. A "final email" followed by another email is a lie your domain pays for.

## What to expect in 2026

| Metric | Benchmark |
|---|---|
| Reply rate, baseline for a well-run campaign | **3–5%** |
| Reply rate, tightly targeted campaigns | 10–18% |
| 2026 average (B2B) | ~2–3% reply, ~28% "open" — compressed from 3–4% reply in 2024 |
| Small campaigns (<50 recipients) | ~5.8% reply vs ~2.1% for large sends |
| Verified vs unverified lists | roughly **2× the reply rate** |
| Bounce ceiling | **< 2%** |
| Spam complaint ceiling | **< 0.3%** (operate at < 0.1%) |

**Opens are the weakest number here.** Machine fetches — privacy proxies, corporate scanners,
security appliances — are real HTTP requests and are not people. In one audited account the twelve
campaigns ranked by open rate came out almost exactly backwards from their ranking by value.
Optimize on reviewed human reply → positive reply → meeting → deal.

## What changed in 2026

- **Bulk-sender rules are enforced by all three majors.** Google and Yahoo since 2024, **Microsoft
  since May 2025**. Complaints must stay under 0.3% and bounces under 2%.
- **The penalty escalated from filtering to rejection.** Mail that fails the checks increasingly
  doesn't arrive anywhere — there is no spam folder to recover from.
- **Microsoft requires full DMARC alignment above ~1,000 emails/day** to its domains
  (Outlook.com, Hotmail, M365), a much lower threshold than Google's ~5,000.
- **One-click unsubscribe (RFC 8058) is table stakes**, and SPF/DKIM/DMARC are mandatory, not
  optional.
- **Infrastructure decides deliverability more than copy does.** Most 2026 failures trace to data
  quality, authentication gaps and engagement signals — not subject lines.
- **Domain hygiene tightened:** 2–3 mailboxes per domain is the safe ceiling for cold outreach, and
  new mailboxes should start at 5–10 sends/day and ramp over 4–6 weeks.
- **AI-written outreach is now filtered as a category** by AI-assisted spam filters, and in the EU
  the AI Act adds disclosure and personalization obligations. Generic model output — the "I hope
  this email finds you well / I noticed your company is doing great things" register — is a
  liability, not a shortcut.

Practical consequence: **deliverability work comes first, copy second.** A perfect email from an
unauthenticated domain at the wrong volume never gets read. See the `cold-email-deliverability`
skill.

## Sources

Benchmarks and 2026 rule changes cross-checked against, among others:

- [Apollo — expected reply rate for a well-run outbound campaign](https://www.apollo.io/insights/whats-the-expected-reply-rate-for-a-well-run-outbound-cold-email-campaign)
- [Instantly — cold email reply rate benchmarks](https://instantly.ai/blog/cold-email-reply-rate-benchmarks/)
- [Woodpecker — statistics from 20M+ cold emails](https://woodpecker.co/blog/cold-email-statistics/)
- [Martal — B2B cold email statistics 2026](https://martal.ca/b2b-cold-email-statistics-lb/)
- [Puzzle Inbox — reply rate benchmarks by segment](https://puzzleinbox.com/blog/cold-email-reply-rate-benchmarks-2026-by-segment)
- [Litemail — Microsoft cold email policy 2026](https://litemail.ai/blog/microsoft-cold-email-policy-2026)
- [Unify — cold email 2026: domains, deliverability, sequences](https://www.unifygtm.com/explore/cold-email-2026-domain-setup-deliverability-sequences)
- [SalesTarget — B2B email deliverability 2026: what changed](https://salestarget.ai/articles/b2b-email-deliverability-2026-what-changed-sales-teams)
- [Puzzle Inbox — cold email compliance by country](https://puzzleinbox.com/cold-email-compliance/)

Norbelys' own writing on the same questions: [cold email benchmarks
2026](https://norbelys.com/blog/cold-email-benchmarks-2026/) · [half your opens are
robots](https://norbelys.com/blog/half-your-opens-are-robots/) · [the follow-up sequence
curve](https://norbelys.com/blog/cold-email-follow-up-sequence-curve/) · [A/B testing and sample
size](https://norbelys.com/blog/cold-email-ab-testing-sample-size/)
