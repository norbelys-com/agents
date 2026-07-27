# The playbook that worked — an audited case study

A production Norbelys account ran **twelve B2B campaigns** into the same market (healthcare
providers, one country, ~23,000 sends). One campaign produced real conversations. Eleven produced
essentially nothing. Everything below is what the audit found, distilled into rules you can apply
to any vertical.

Names, brands and contact details are deliberately omitted — the value is in the structure.

## What the numbers looked like

| Campaign | Sent | "Open" rate | Human replies |
|---|---:|---:|---:|
| **The winner** (one city, one provider type) | 2,300 | 23.3% | conversations + known sales |
| A second city campaign | 1,592 | 18.9% | one unrecognized quote request |
| Independent professionals | 3,382 | 15.3% | 0 |
| The biggest city, mixed list | 11,641 | 12.1% | 1 (a hostile reply, auto-labelled "interested") |
| Eight more verticals/cities | 138–702 each | 0.8–6.8% | 0 |

Three things this table teaches, and they are the whole point:

1. **Open rate ranked the campaigns almost exactly backwards from value.** The 12.1% campaign with
   11,641 sends produced one hostile reply. Optimizing on opens would have doubled down on it.
2. **The largest campaign was the worst.** It was scaled before anyone knew whether the message
   worked.
3. **The winner did not win on copy.** Its copy was comparable to the others'. It won on structure.

## Why the winner won — five structural differences

1. **A coherent audience.** 788 of its 789 contacts were the same kind of organization. Every
   sentence in the email was true for every recipient.
2. **A concrete operational problem.** Not "improve your efficiency" — one specific failure the
   reader lives with weekly, stated in their own vocabulary.
3. **A low-friction CTA: reply if this is worth a conversation.** No calendar link, no channel
   switch, no download. The success event was the reply itself.
4. **Complete plain text.** Its `text` part carried the whole message and matched the HTML. In the
   eleven losing campaigns, every arm's `text` was under 100 characters — 5–21% of what the HTML
   said.
5. **Slower configured speed.** Fewer new leads per day and a wider gap between sends than the
   campaigns that were built later and pushed harder.

## Why the eleven failed — five root causes

### 1. Overlapping, mismatched audiences

- The biggest campaign held 11,869 independent professionals among 14,515 contacts — while its
  copy talked about "your institution's operation".
- Several campaigns shared thousands of contacts with each other; one pair overlapped 100%.
- The same person received incompatible pitches from different campaigns. That produces fatigue,
  confusion and adversarial replies — not just a wasted send.

**Rule:** mutually exclusive segments, one campaign per person, assigned in a fixed priority order
(specific vertical → large org → public sector → by-city → independent professional).

### 2. Writing to the wrong inboxes

At least 53 addresses in the winning list alone were customer/patient support inboxes. The one
famous "they didn't understand the product" reply came from one of them: a support agent read a B2B
sales email and answered as if a customer were requesting service.

**Rule:** exclude support/PQRS/billing/claims/generic inboxes before enrolling. Prioritize
management, operations, admissions, scheduling coordination.

### 3. Broken multipart

Every losing arm had a stub `text` part and a full HTML body, and several combined a resource link
*and* a messaging-app link — two CTAs in one email.

**Rule:** `text` must be semantically equal to `html`. One CTA. No link in the first touches.

### 4. Scaling before signal

The losing campaigns ran **seven touches**, a `newPerDay` in the thousands and a three-minute
interval. The winner ran a lower daily cap and a five-minute interval; the runner-up had only three
touches. More than 7,600 messages ended in `failed` across the new campaigns — against a global
bounce rate of 1.39%, so those were **not** invalid addresses. Nobody noticed, because nobody was
reading anything but the open rate.

**Rule:** pilot shape first (4 touches, 15–50 new leads/day, 100–150 contacts per arm). Watch
`failureCode`. Scale only on reviewed positive replies.

### 5. Analytics read without judgement

- A hostile reply was auto-classified `interested`.
- An explicit quote request was auto-classified `uncategorized` — a real opportunity, missed.
- Known closed sales were not attributed to any campaign, so the API could not prove which campaign
  produced revenue.
- A raw click counter showed 264 clicks; after excluding machines and deduplicating per message,
  the same campaign had 19 real human click activities. A 14× difference in the number you would
  have put in the report.

**Rule:** read replies by hand for the first 300. Quote human, deduplicated numbers, and say which
kind you are quoting. Track meetings and deals, or you cannot prove anything.

## The rebuild, as applied

**Phase 1 — stop losing signal.** Keep the winner running untouched as the control. Pause every
campaign with no real positive signal. One active campaign per person. Apply a reply, unsubscribe,
bounce or stop request from anyone at a company to *all* of that company's sequences.

**Phase 2 — rebuild mutually exclusive audiences.** Assign in priority order; exclude independent
professionals from campaigns that promise to fix an institution's operation; exclude support
inboxes; exclude anyone already active in another campaign; exclude everyone who replied, bounced,
unsubscribed or asked to stop.

**Phase 3 — one short sequence, one CTA.** Four messages (days 0/3/7/14), at most two arms each,
complete plain text, no messaging-app link in the first two, a single ask: reply. No claim that is
not evidenced.

**Phase 4 — pilot before scale.** Control + one challenger segment, 100–150 valid contacts per arm,
every human reply reviewed by hand, iterate at 300 delivered or 10 human replies. Scale only with
reviewed positive signal and no operational anomalies. Guardrails: bounce < 2%, failed < 1%, human
reply > 1.5%, reviewed positive > 0.5%, zero contacts in more than one campaign.

The pilots that were built this way used: one organization type per campaign, corporate addresses
never contacted before, three healthy senders across three domains, four steps, one reply CTA,
15 new contacts per day, Tuesday–Thursday inside a five-hour window, no open or click tracking at
all, and no commercial links — so the only measurable outcome was a human reply.

## The base message

This is the shape that produced conversations, with the specifics genericized. Note what it does
**not** do: no greeting gymnastics, no company boilerplate, no link, no calendar, no second ask.

> **Subject:** `unanswered appointment requests`
>
> Hi [name],
>
> I'm writing about how [company] handles appointment requests.
>
> When the front desk is busy or closed, what happens to the calls and messages that go
> unanswered?
>
> [Product] answers those requests 24/7, understands what the person needs, and books or confirms
> using the process you already have. The point is that an unanswered call doesn't end up as a lost
> appointment.
>
> Does it make sense to spend 15 minutes looking at where requests are going unanswered?

Line by line:

| Line | Job |
|---|---|
| Subject | 2–4 lowercase words naming *their* problem, not your product |
| "I'm writing about how [company] handles…" | establishes in one line that this is a B2B operations conversation — the audit's fix for support inboxes answering as if a customer wrote |
| The question | makes them picture their own operation; no adjectives, no statistics |
| The product line | one sentence, plain words, says what it **is** and what it **does** — and, critically, that it *understands* the request rather than just routing it |
| The CTA | one ask, low commitment, framed as *whether it makes sense*, not as *book now* |

**The stand-alone test** that came out of this account: *if the reader saw only this email, would
they know what the product is and what it actually does?* Roughly 60% of the losing campaigns'
follow-ups failed that test — they were "just checking in" messages that never restated the offer.

## Where the earlier, longer version was right

The same account had run a longer arc earlier: **7 touches over ~39 days**, gaps growing
`0, 2, 3, 4, 7, 10, 13`, each touch a different angle (opening problem → the cost they already pay
→ availability → how it works → the team/process → risk reversal → breakup), two arms per touch.

That structure is good — **once the message is proven.** Ported onto an unvalidated message and a
mixed audience, it multiplied a failing email by seven. Earn the long arc; do not start with it.

## The five rules, if you remember nothing else

1. One coherent audience per campaign; one campaign per person.
2. One concrete problem, one plain-language product line, one low-friction ask.
3. Complete plain text, matching the HTML.
4. Pilot small and slow before scaling; watch failures, not opens.
5. Read the replies yourself.
