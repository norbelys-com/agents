---
name: cold-email-writing
description: Write cold emails that get replies — pick the right type of email (problem-first, trigger, referral, permission, case-study, value-first, competitor-switch, question-only, breakup, re-engagement…), structure it, write the subject line, and build the follow-up sequence. Includes a teardown of a real 7-touch campaign that produced revenue, worked examples in English and Spanish, 2026 benchmarks and the failure modes that kill reply rates. TRIGGER when the user asks to write, review, rewrite or improve a cold email, an outreach sequence, a follow-up, a subject line, or asks "why is nobody replying".
metadata:
  version: 1.0.0
---

# Writing cold email

The craft, independent of any tool. For building the campaign inside Norbelys — audience, pacing,
A/B, the launch gate — use **`norbelys-campaigns`**. For getting it delivered at all, use
**`cold-email-deliverability`**.

| Reference | Read it when |
|---|---|
| `references/email-types.md` | choosing the shape: 12 types, when each wins, worked examples (EN + ES) |
| `references/the-campaign-that-paid.md` | you want the teardown of a real 7-touch sequence that produced revenue |
| `references/subject-and-structure.md` | writing the subject, the opener, the ask; length and formatting rules |
| `references/sequences-and-benchmarks.md` | cadence, angle rotation, breakups, and what numbers to expect in 2026 |

## 1. Before writing a word

Answer these four. If you cannot, writing is premature — the email is not the problem.

1. **Who exactly?** One role, one kind of company. If a sentence would not be true for everyone on
   the list, you have two lists.
2. **What breaks for them, concretely?** Not "inefficiency" — the specific thing that goes wrong on
   a Tuesday, in their words.
3. **What do you actually do, in one sentence a stranger understands?** Strip your brand name from
   the sentence. Does it still say what they'd be buying?
4. **What is the single ask?** One. The lowest-friction one that still qualifies.

## 2. The anatomy that works

```
subject     2–4 words, lowercase, names THEIR situation, looks internal — never a pitch
opener      one line proving this is about them and their operation, not about you
problem     one concrete failure they recognize, stated flatly, no adjectives
product     one plain sentence: what it is + what it does + (if it matters) HOW
ask         one question, easy to answer yes / no / not-me
```

- **50–125 words.** Under 50 there is no room for a real problem statement; over ~125 the ask gets
  buried and reply rates drop.
- **One CTA.** "Reply, or book a call, or message me" is the same as no ask at all.
- **Zero or one link**, and none at all in the first two touches if you can help it.
- **No signature block in the body** if your tool appends one; end on the question.
- **Plain text that reads like a person typed it.** No banners, no images, no brochure formatting.
- **Every email stands alone.** Test: *if this were the only one they read, would they know what
  this is and what it does?* Roughly 60% of the follow-ups in the audited campaign in
  `references/the-campaign-that-paid.md` failed that test before it was fixed.

## 3. Pick the type before you write

Full catalog with examples in `references/email-types.md`. The short decision table:

| What you have | Type | Ask |
|---|---|---|
| Nothing but the segment | **Problem-first (PAS)** — the workhorse | reply |
| A recent, specific event (funding, hire, launch, posting) | **Trigger** | reply |
| A shared connection or an internal pointer | **Referral** | reply / intro |
| A senior, guarded prospect | **Permission** or **question-only** | one-word answer |
| A comparable customer with an evidenced result | **Case study** | reply |
| A genuinely useful asset with no strings | **Value-first (give)** | none, or reply |
| They visibly use a competitor | **Competitor-switch** | reply |
| A local/industry fact everyone in that market lives with | **Local anchor** | reply |
| Silence after 4+ touches | **Breakup** | yes/no/not-now |
| An old thread that went cold | **Re-engagement** | reply |

The best available type beats the best-written email of a weaker type. A trigger email with an
ordinary sentence outperforms a beautiful generic one.

## 4. The rules that actually move reply rate

**Personalization that counts.** Context beats names. A first name in the *subject* correlates with
**12% fewer replies** — it signals automation. What works is a line only true for them: their city,
their situation, their trigger. Name their company **once**, in the opening, never again in the CTA
(twice reads like mail-merge).

**Never claim what you cannot evidence.** A percentage in the copy invites "where's that from?" in
the reply. If you have a verified number, use it once and make it specific. If you do not, describe
the mechanism instead — mechanisms are always true.

**Say what it does, not just what it replaces.** In the audited campaign, the copy said the product
"answers and books", which readers heard as a dumb phone menu. One clause — that it *understands
what the person needs* — changed how the whole offer read. Find your equivalent clause.

**Write the ask as a question they can answer in three words.** "Does it make sense to look at
this?" outperforms "Are you interested?" because it asks about the *thing*, not about their
feelings. Best of all is a question where **no** and **not me** are useful answers too.

**Match the language and register.** Formal *usted* markets and casual *tú* markets punish the
wrong choice instantly. Write in the vocabulary they use for the problem, not the vocabulary your
product page uses.

## 5. The failure modes

| Symptom | Real cause |
|---|---|
| High opens, zero replies | the message failed, not the subject — opens rank campaigns backwards |
| Replies asking "who are you / what is this?" | no product line, or a product line only an insider parses |
| Hostile replies | wrong audience, or writing to a support/patient/billing inbox |
| Replies from the wrong person | the copy speaks to a role your list does not contain |
| Nobody answers the follow-ups | "just following up" with no new angle |
| Interest that dies after the reply | you claimed a number you cannot back |
| Reply rate drops as volume grows | you scaled before the message worked |

## 6. Reviewing someone else's cold email

Score it against this list, in order, and stop at the first `no`:

- [ ] Is every sentence true for everyone on the list?
- [ ] Does the first line prove it is about them?
- [ ] Is there one concrete problem, in their vocabulary?
- [ ] Does a stranger learn what this is and what it does?
- [ ] Is there exactly one ask, answerable in three words?
- [ ] 50–125 words? Zero or one link? No unevidenced claims?
- [ ] Does the plain-text version carry the whole message?
- [ ] Does each follow-up bring a genuinely new angle?
- [ ] Does the sequence end with a real breakup that makes "no" easy?

## 7. What to expect (2026)

Baseline for a well-run campaign: **3–5% reply rate**; well-targeted small campaigns reach 10%+.
Averages compressed from 3–4% (2024) to ~2–3% (2026) as inboxes saturated and filters tightened.
Small, tight lists beat blasts decisively — campaigns under ~50 recipients average about **5.8%**
replies versus **2.1%** for large sends, and verified lists roughly double the reply rate of
unverified ones. **Follow-ups carry ~55% of all replies**, and 4–7-touch campaigns outperform
1–3-touch ones by a wide margin.

Numbers, sources and what changed in 2026 (Microsoft/Google bulk-sender enforcement, DMARC
alignment thresholds, AI-content disclosure): `references/sequences-and-benchmarks.md`.
