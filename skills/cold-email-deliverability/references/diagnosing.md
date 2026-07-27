# Diagnosing bad deliverability

Work top-down. Each step is cheaper than the one below it and more likely to be the cause.

## 0. First, define the symptom precisely

| Symptom | What it usually is |
|---|---|
| Bounces spiked | the list |
| Delivered but no engagement at all | placement (spam folder) |
| Engagement dropped only at one provider | that provider's policy, or volume to it |
| `failed` messages that are not bounces | an operational fault: credentials, content, retries |
| Everything dropped at once, same day | you changed something — DNS, volume, mailbox, copy |
| Slowly declining over weeks | reputation erosion: list quality or complaint rate |

"It went to spam" and "it bounced" have nothing in common. Establish which one you have before
theorizing.

## 1. Authentication

- SPF: one record, ≤10 lookups, includes every sender.
- DKIM: selector resolves, signature verifies on a real received message.
- DMARC: exactly one `_dmarc` record; `rua=` set; reports arriving.
- **Alignment:** do reports show pass **for your `From:` domain**? (Passing for the ESP's domain
  is not passing.)

Run https://norbelys.com/tools/domain-health-checker/ first — it covers all of this in one shot.
Then confirm with a real message: https://norbelys.com/tools/email-header-analyzer/

## 2. Volume and change

The single most common cause of a sudden drop is a change you made:

- volume jumped (new mailboxes, higher caps, a campaign resumed, a big enrollment landed)
- a new mailbox or domain joined the rotation without warmup
- a campaign was paused and resumed, dumping a backlog
- tracking was switched on, or the tracking domain changed
- the copy changed and now has more links or a heavier HTML body

Roll back to the last configuration that worked. Do not change two things at once while
diagnosing.

## 3. The list

```
bounce rate over the last 7 days   → > 2% means the list, not the copy
complaint rate                     → > 0.1% is a warning, > 0.3% is an emergency
hard bounces (unknown user)        → each one is a hygiene failure
```

Fixes: verify before sending (import through `/v1/people/bulk` and filter on
`email_sendable = yes`), exclude role and free-mail addresses, drop anything older than ~12 months
without re-verification, and never re-import a list that already bounced.

Clean an existing list: https://norbelys.com/tools/email-list-cleaner/

## 4. The message

| Check | Why |
|---|---|
| Number of links | 1–2 maximum; zero in the first touches |
| Link domain | should match the `From` domain (a mismatched shared tracking domain is a liability) |
| Plain-text part | must be complete and semantically equal to the HTML — a stub is a real signal |
| Images | an image-only body with no text is a classic spam pattern |
| Attachments | do not attach anything in cold outreach |
| Tracking | on a brand-new domain, consider `plainTextMode: true` — no pixel, no rewriting |
| Subject | no ALL CAPS, no fake `Re:`, no `[URGENT]` |

Word-level "spam checkers" are a weak signal — over-claiming is what gets punished, not vocabulary.
Still useful as a sanity check: https://norbelys.com/tools/spam-word-checker/

## 5. Reputation

- Blocklist the **sending domain** and the **tracking domain**:
  https://norbelys.com/tools/blocklist-checker/
- If listed, follow that list's delisting process — and fix the cause first, or you will be relisted.
- Check the sending IP if you run your own relay; on a managed provider the IP is theirs, and your
  domain reputation is what you control.

## 6. The receiver

Read outcomes **per receiving provider** (`inbox_providers`), never as one average.

- One provider bad, others fine → you tripped that provider's specific policy. Reduce volume to it
  sharply, keep sending to the others, rebuild over weeks.
- All providers degrading together → authentication, list or volume (steps 1–3), not a policy.
- Compare `delivery_authentication` (what you sent vs what DMARC reporters observed) — the closest
  thing to ground truth about how the outside world sees your mail.

## 7. Escalate to structure

If steps 1–6 are clean and engagement is still zero, the problem is not deliverability — it is the
campaign. Wrong audience, wrong message, wrong ask. Go to the `norbelys-campaigns` skill and read
`references/playbook-that-worked.md`: an account there had eleven campaigns with clean
deliverability, healthy open rates and zero replies, and every cause was structural.

## Recovery protocol for a damaged domain

1. Stop all cold sending from that domain. Keep warmup running.
2. Fix the underlying cause — do not restart until you can name it.
3. Warm at reduced volume for 2–4 weeks.
4. Return to cold sending at ~25% of the previous volume; ramp 10–20% weekly.
5. Meanwhile, run outreach from a different, healthy secondary domain — this is why you keep more
   than one.
6. Accept the timeline. Reputation is earned in weeks and lost in a day; the reverse is not true.
