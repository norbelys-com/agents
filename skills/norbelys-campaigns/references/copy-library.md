# Copy library — subjects, openers, CTAs, the follow-up arc

Patterns, not templates to paste. Every one of them still needs the reader's own vocabulary, one
concrete problem, and a claim you can evidence.

## Subject lines

**Shape:** 2–5 words · lowercase · names *their* problem or situation · no punctuation gimmicks ·
no company name · no "quick question about your business" filler.

The subject's only job is to look like an email a colleague sent, not a campaign.

| Pattern | Example |
|---|---|
| The problem, named flatly | `unanswered calls` · `citas que quedan sin respuesta` |
| The moment it happens | `after hours` · `fuera de horario` |
| The cost | `missed appointments` · `citas perdidas` |
| The question, truncated | `who handles this?` · `¿quién lo maneja?` |
| The referral shape (touch 4+) | `wrong person?` · `¿la persona correcta?` |
| Breakup | `closing the loop` · `cierro el tema` |

Avoid: ALL CAPS, `Re:` fakery, emoji, `[URGENT]`, personalization tokens in the subject that break
if empty, and anything a marketing automation tool would write. Words like *guarantee*, *free* or
*urgent* are not automatically spam — over-claiming is. A legitimate sentence in the reader's
language beats keyword avoidance.

**Preheader** (`content.preheader`, ≤300 chars): the second half of the subject's thought, not a
repeat of it. `unanswered calls` + *"how many ring out at peak — and where they go"*.

## Openers

The opening line does one job: prove this is a real, specific message about **their** operation.
The audit's most expensive lesson — a support inbox answering a sales email as if a customer had
written — was fixed by an opening line that framed the conversation as B2B operations in the first
sentence.

| Pattern | Example |
|---|---|
| The operations frame | "I'm writing about how {{ company \| default: 'your team' }} handles appointment requests." |
| The question about their process | "When the front desk is busy or closed, what happens to the calls that go unanswered?" |
| The observed pattern | "Something I keep seeing in clinics in {{ city \| default: 'the region' }}: …" |
| The specific trigger | "You're hiring three more schedulers — is the queue the reason?" |

Never open with: who you are, what your company does, "hope you're well", "I'll be brief", or a
compliment about their website.

## The product line

One sentence. Plain words. It must answer *what is it* and *what does it do for me*, and — if the
distinction matters in your category — *how* it does it. In the audited account, roughly 60% of
follow-ups never said what the product was at all, and the ones that did said "it answers and
books", which readers heard as a dumb phone menu. The fix was one clause: it *understands what the
person needs*.

```
[Product] answers every call and message 24/7, understands what the person needs,
and books, confirms or reschedules using the process you already have.
```

Test it: strip the brand name. Does the sentence still tell a stranger what they'd be buying?

## The CTA ladder

Pick **one**, and the lowest one that still qualifies the reply:

| Friction | CTA | Use when |
|---|---|---|
| lowest | "Does it make sense to look at this?" / "¿Le hace sentido que le muestre?" | touches 0–1, always |
| low | "Want me to send how it'd work for you?" | after a reply, or touch 2+ |
| low | "Is this something you handle, or should I ask someone else?" | touch 3+, doubles as a referral ask |
| medium | "Worth 15 minutes?" | touch 2+, when the offer is understood |
| high | a calendar link | only after they engaged; never in touch 0 |

Rules: never two asks in one email. No link in touches 0–1. Never "let me know if you're
interested" — that asks the reader to do the framing work. A question that can be answered *yes*,
*no* or *not me* is the highest-converting ask in cold email, because all three answers are useful.

## The 4-touch pilot arc

| Touch | `waitDays` | Angle | CTA |
|---|---|---|---|
| 0 | 0 | the opening problem, one concrete failure | reply |
| 1 | 3 | a different symptom — a cost they already pay | reply |
| 2 | 4 | how it works / what actually changes | reply, or one link |
| 3 | 7 | risk reversal **or** breakup | reply, easy "no" |

Every touch restates what the product is, in its own words. No "just following up" — a follow-up
with no new angle is a wasted send that teaches the reader to ignore the thread.

## The proven long arc (only after signal)

7 touches, ~39 days, gaps `0, 2, 3, 4, 7, 10, 13`:

| Day | Angle |
|---|---|
| 0 | the opening problem |
| 2 | the cost they already pay for it (an adjacent symptom) |
| 5 | availability — nights, weekends, holidays |
| 9 | proof: how it works, what changed for someone like them (**evidenced claims only**) |
| 16 | the team angle — what the staff stops doing; or a referral ask |
| 26 | risk reversal — a pilot, a guarantee, no migration, fixed price |
| 39 | breakup — loss aversion, or a 1-2-3 "which is it?" |

Growing gaps are deliberate: early touches ride the memory of the first, later ones need distance
to avoid reading as pressure.

## Breakup patterns

The highest-reply message in most sequences, because it is the easiest to answer.

- **The clean close:** "I'll stop here — if this isn't a priority right now, no problem. If it is
  later, just reply and I'll pick it up."
- **The 1-2-3:** "Reply with a number: 1) not a priority, 2) wrong person, 3) send me the detail."
- **The loss frame** (only with a real, verifiable consequence): "Every week this runs, [concrete
  cost they already stated]. Worth 15 minutes?"

Never fake scarcity, never "last chance", never a fake final notice.

## Language and register

- Write in the reader's language, and in their register. Formal *usted* markets and casual *tú*
  markets punish the wrong choice immediately.
- Match the vocabulary they use for the problem, not the vocabulary your product docs use.
- Regional anchors work when they are true and checkable (a known local practice, a real
  constraint everyone in that city has). They fail loudly when generic.
- If you localize a sequence to another city or country, **the anchors change; the product line and
  the structure do not.**

## Length

44–98 words is the working band. Under 44, there's no room for a real problem statement plus a
product line. Over ~100, reply rate drops and the ask gets buried. Count the words of the final
render — merge tags expand.

## What to test in A/B (one at a time)

1. The **angle** of touch 0 (which problem you lead with) — the highest-leverage test.
2. The **subject** for the same body.
3. The **CTA** wording — question vs. statement.
4. **Length** — the tight version vs. the full version.

Not worth testing until the above are settled: greeting variants, spintax combinations, signature
formatting, send-time micro-changes.

## Anti-patterns (each one cost a real campaign)

| Anti-pattern | Why it fails |
|---|---|
| Two CTAs ("reply, or WhatsApp me, or book") | splits intent; readers do neither |
| A `text` part that's a stub of the HTML | breaks previews and clients; measurably worse |
| "Just following up" with no new angle | trains the reader to ignore the thread |
| Percentages you cannot evidence | dies the moment they ask in the reply |
| The company name in every paragraph | reads as mail-merge |
| The same copy for institutions and independents | one of them knows it wasn't written for them |
| A calendar link in touch 0 | asks for commitment before establishing relevance |
| Optimizing on opens | ranks campaigns backwards (see the case study) |
