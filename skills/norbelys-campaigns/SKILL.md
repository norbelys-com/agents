---
name: norbelys-campaigns
description: Build a cold-email campaign in Norbelys that actually gets replies — audience selection, cadence shape, copy anatomy, merge tags (Liquid + spintax), A/B setup, pacing and the pre-launch gate. Encodes the lessons of an audited production account where one campaign beat eleven others and the eleven failed for structural, reproducible reasons. TRIGGER when the user asks to create, write, fix, review or scale a Norbelys campaign, sequence, program or outreach copy; when they ask "what should my follow-ups say", "why is nobody replying", or want an agent to build a campaign end to end.
metadata:
  version: 1.0.0
---

# Building a Norbelys campaign that gets replies

The wire format is in the **`norbelys-api`** skill (`references/campaigns.md`). This skill is
about the decisions — the ones that decide whether the campaign produces conversations or noise.

Depth in `references/`:

| File | Read it when |
|---|---|
| `references/playbook-that-worked.md` | before designing anything — the audited case study: what won, what failed, why |
| `references/merge-tags.md` | writing any copy with variables (Liquid, spintax, defaults) — **a wrong tag silently drops the email** |
| `references/copy-library.md` | writing subjects, openers, CTAs, and the follow-up arc |
| `references/pacing-and-safety.md` | volumes, ramp, windows, auto-pause thresholds, compliance |

For the craft of the emails themselves — the 12 types of cold email, the data behind subject lines,
sequence design and a full teardown of a sequence that produced revenue — use the
**`cold-email-writing`** skill.

## 0. The order of operations (this is the whole skill)

**Audience → offer → copy → pacing.** In that order, and each one dominates the ones after it.
No subject line rescues the wrong list. This is not a maxim, it is the finding of the audit in
`references/playbook-that-worked.md`: the campaign that produced conversations and the eleven that
produced nothing used *comparable copy*. They differed in audience coherence, CTA friction,
plain-text parity and speed.

## 1. The build loop

```
1  clarify the ICP and the ONE ask          →  no API call; ask the user
2  build a mutually exclusive audience      →  fields + people/bulk + segments
3  check the sending setup is ready         →  senders + SPF/DKIM/DMARC + warmup
4  write 4 touches × 2 arms                 →  programs.create with steps[]
5  attach senders, enroll, DO NOT launch    →  programs.senders.add + programs.enroll
6  test-send every arm to a real inbox      →  messages.create { test: true }
7  run the pre-launch gate (§7)             →  a checklist, not a vibe
8  get explicit human confirmation          →  then programs.launch
9  read replies, not opens                  →  messages?direction=inbound + analytics
10 iterate at 300 delivered or 10 replies   →  whichever comes first
```

Steps 1–7 an agent can do alone. **Step 8 is never an agent's decision.** `launch` puts real mail
in front of real people, permanently.

## 2. Audience — where campaigns are won and lost

Rules, each one earned from a failure that cost thousands of sends:

1. **One campaign per person, always.** A person reachable from two campaigns will receive two
   incompatible pitches and reply to neither, or reply angrily. Before enrolling, exclude everyone
   already enrolled elsewhere: `{ "field": "program", "op": "not_in", "value": ["prg_a","prg_b"] }`.
2. **Segments must be mutually exclusive.** Assign each person to exactly one bucket, in a fixed
   priority order — specific vertical → large org → public sector → by-city → independent
   professional. Overlap is the single most common structural defect.
3. **The copy must be true for every person in the segment.** A message that says "your clinic's
   operation" sent to an independent professional reads as a mistake. If one sentence does not fit
   part of the list, that part is a different campaign.
4. **Exclude the wrong inboxes.** Customer-service, patient/user support, PQRS, billing, claims,
   collections and generic `info@` addresses do not buy anything, and writing to them produces
   confused, hostile or off-topic replies that pollute your reply data. Filter on `email_role` and
   on local-part patterns before enrolling.
5. **Deliverable, corporate first.** `email_sendable eq yes` **and** `email_free eq no`. Free-mail
   addresses (gmail/hotmail) are usually personal data with a stricter legal footing and worse
   engagement in B2B. Start with corporate domains; expand later if you must.
6. **Size the pilot, not the list.** 100–150 valid contacts per arm is enough to learn something.
   Enrolling 15,000 people before you know whether the message works just spends the list.
7. **Check the number before you enroll.** `GET /v1/people?segmentId=seg_…&limit=1` → `total`.

## 3. Sending setup gate

Before writing a word of copy, confirm:

- **SPF, DKIM and DMARC published and aligned** for every sending domain, one `_dmarc` record each.
- **Sending domain ≠ your main corporate domain.** Use a secondary domain for cold outreach.
- **Mailboxes warmed** — 2–4 weeks for a new domain, ramping volume, warmup left on permanently.
- **Reply path works:** IMAP connected (otherwise stop-on-reply is blind) and `replyTo` points
  somewhere a human reads.
- **Enough mailboxes for the volume you plan**, not the other way round: decide volume from
  capacity, never capacity from ambition.

Details: the `cold-email-deliverability` skill.

## 4. Cadence — short first, long only after signal

**The pilot shape: 4 touches, days 0 / 3 / 7 / 14, two arms each.** That is `waitDays` of
`0, 3, 4, 7` (each `waitDays` is the gap *after the previous step*, not the absolute day).

Why short: a 7-touch, 39-day arc is a great structure **for a message you already know works**.
Running seven touches before you have a single reply just multiplies an untested message by seven
and burns the list you would have needed for the fixed version.

Each touch must earn its existence with a **new angle**, never "just following up":

| Touch | Job |
|---|---|
| 0 | the opening problem — one concrete operational failure the reader recognizes |
| 1 | a different symptom of the same problem (a cost they already pay) |
| 2 | how it actually works / what changes, concretely |
| 3 | risk reversal or breakup — make "no" easy and cheap to say |

Once a shape produces replies, extend to 5–7 touches over ~30–40 days with growing gaps
(2 → 3 → 4 → 7 → 10 → 13) and add proof, team/process and referral angles. The full arc is in
`references/copy-library.md`.

`stopCondition: "reply"` — always. Stopping on `open` or `click` stops on bots and link scanners.

## 5. Copy anatomy

A message that gets replies, every time:

```
subject     2–5 words, lowercase, no pitch, no punctuation gimmicks
opening     one question about THEIR operation, not about you
problem     one concrete, recognizable failure — no adjectives
product     one sentence: what it is and what it does for them, in plain words
CTA         ONE ask, the lowest-friction one that still qualifies: a reply
```

Hard rules:

- **44–98 words.** If it does not fit, the ask is not clear enough yet.
- **One CTA.** Not "reply or book or WhatsApp". Two asks is the same as none. On touches 0 and 1,
  the ask should be **a reply** — no link, no calendar, no channel switch.
- **Maximum 1–2 links, and none at all in the first two touches** if you can avoid it. Links are
  the easiest thing for a filter to hold against a cold message.
- **Every message must stand alone.** Test: *if this were the only email they read, would they know
  what this is and what it does?* Follow-ups that only reference the previous one are wasted sends.
- **The plain-text part must say the whole thing.** Never ship a `text` that is a 60-character stub
  of a 600-character HTML body — some clients render it, previews summarize it, filters compare
  them, and some readers simply prefer it. Semantic parity between `html` and `text` is
  non-negotiable. Consider `plainTextMode: true` and skip HTML entirely.
- **Only verifiable claims.** No percentage, saving or result goes in the copy unless you can point
  at the evidence. Made-up numbers are the fastest way to lose a deal in the reply thread.
- **No brand-name repetition.** The company name once per email, in the opening — never again in
  the CTA. Repeating it reads like mail-merge.
- **No signature in the body.** The mailbox's `signatureHtml` is appended automatically; every
  message ends on the question.
- **Write in the reader's language and register.** Match how they'd talk about the problem, not how
  a vendor writes about a product.

## 6. Variables, A/B and personalization

**Merge tags** — the one rule that will bite you: a bare `{{tag}}` with no `| default:` **is a hard
render error and that email is silently skipped**, not sent with a blank. Always
`{{ company | default: 'your company' }}`, single quotes inside the tag. Full rules, filters,
spintax and conditionals → `references/merge-tags.md`.

**Personalize with fields you actually have.** Check coverage before you build a tag into the
opening line: a field present on 40% of the list means 60% of your openings fall back to generic.
Do not invent a "company" field the CRM does not have; use what the import really carries.

**A/B**: two arms per step, maximum, during a pilot. Test **one thing at a time** — the angle, or
the subject, or the CTA. Two arms that differ in three ways teach nothing.

- `abMode: "ai_percentage"`, `abTestPct: 50`, `abMinSample: 100` for automatic winner selection.
- `abWinningMetric`: **`reply`** (or `positive_reply`). Use `click` only when the CTA genuinely is
  a link and clicking is the intended conversion — and remember raw click counters include machines.
- Keep the footer and links identical across arms, or you are testing the footer.

## 7. The pre-launch gate

Run every line. A `no` is a blocker, not a note.

**Audience**
- [ ] every person appears in exactly one campaign
- [ ] the segment's `total` matches what you intend to send, and you have seen the number
- [ ] role/support/billing inboxes excluded
- [ ] `email_sendable eq yes`; free-mail excluded or a deliberate decision
- [ ] suppression list respected (enroll enforces it — read the `suppressed` count it returns)

**Copy**
- [ ] every message stands alone and says what the product is
- [ ] one CTA per message; no link in touches 0–1
- [ ] `text` is complete and semantically equal to `html`
- [ ] every `{{tag}}` has a `| default:`; a preview render of each arm succeeded
- [ ] no unverifiable claims, no invented numbers
- [ ] the copy is true for **every** person in the segment

**Config**
- [ ] `stopCondition: "reply"`, `autoPauseOnCompanyReply: true`
- [ ] `addUnsubscribe: true`
- [ ] `bouncePauseThreshold: 2`, `spamPauseThreshold: 0.3`
- [ ] window, `activeDays` and `timezone` match the recipients' working hours
- [ ] `newPerDay` is a pilot number (15–50), not the whole list
- [ ] ≥1 live sender attached; mailboxes warmed and under their `dailyLimit`

**Proof**
- [ ] every arm test-sent to a real inbox you control and read there — subject, preheader,
      rendering, links, footer, unsubscribe
- [ ] the human owner has seen the final copy and explicitly said "launch"

## 8. After launch: read replies, not opens

- Primary metrics, in order: **reviewed human reply → positive reply → meeting → deal.**
- Opens are a diagnostic (did it arrive), not a goal. Machine opens are real HTTP fetches and they
  are not people; a 23% open rate next to zero replies means the message failed, not that it won.
- **Read the actual replies, every one, by hand, for the first 300.** Automatic classification will
  mislabel a hostile reply as interested and a genuine quote request as uncategorized. The inbox is
  the ground truth: `GET /v1/messages?direction=inbound&programId=prg_…`.
- Watch `failureCode` on failed sends. Failures that are not bounces mean an operational problem —
  fix it before blaming the copy.
- **Iterate at 300 delivered or 10 human replies, whichever comes first.** Change one thing.
- Scale only when there is reviewed positive signal and no operational anomaly. Guardrails:
  bounce < 2%, failed < 1%, human reply > 1.5%, reviewed positive > 0.5%, zero contacts in more
  than one campaign.

## 9. Agent conduct

- **Never `launch`, `resume`, or `messages.create` without explicit human confirmation** — those
  are the actions that reach real inboxes. `test: true` is still a real send.
- Build as `draft`, show the user the rendered copy and the audience size, then ask.
- If asked to scale a campaign with no reviewed positive replies, say so plainly and propose the
  pilot instead. Volume applied to a message that is not working produces damage, not learning.
- Never write copy that claims a result the user has not evidenced, even if asked to "make it more
  compelling" — offer a verifiable alternative instead.
