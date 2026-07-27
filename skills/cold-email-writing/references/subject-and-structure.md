# Subject lines and structure

What the data says, and what to do with it.

## Subject lines

The counterintuitive finding, replicated across large datasets: **short, boring,
internal-looking subject lines win decisively.**

| Rule | Evidence |
|---|---|
| **2–4 words** | 2-word subjects get ~60% more opens than 5-word; going 2 → 4 words cuts replies ~17.5%; 2–4 words ≈ 46% open vs 34% for 10 words |
| **lowercase** | all-lowercase has the highest open rates across 85M+ analyzed emails — it reads personal, not published |
| **look internal** | subjects that look like they came from a colleague roughly double open rates; buyers categorize before opening |
| **no pitch** | pitching the product in the subject costs ~57% of replies |
| **context, not name** | a first name in the subject correlates with **12% fewer replies** — it signals automation |
| **mobile** | truncation at 30–35 characters makes brevity practical, not just stylistic |

**Good:** `unanswered calls` · `missed appointments` · `after hours` · `hiring ops` · `Q2 forecast`
· `trial delays` · `wrong person?` · `closing the loop`

**Avoid:** salesy verbs (increase, boost, ROI: ~-18% opens) · urgency (ASAP, urgent) · `!!!` / `??`
(~-36% opens) · numbers and percentages (~-46% opens) · emoji · fake `Re:` · empty subjects (more
opens, fewer replies).

**Questions:** only when highly specific. "Need help with [specific challenge]?" performs;
"Quick question?" and "Have 15 minutes?" do not. Default to a statement.

**C-suite:** they get 300–400 emails a day and decide in seconds — but reply *more* often than
non-C-suite when the email passes the filter. Go ultra-concise and understated: a project name, a
trigger, `a question`, `an update`. Anything that smells of sales is rejected on sight.

## Preheader

The second half of the subject's thought — never a repeat of it, never "View in browser".

```
subject:    unanswered calls
preheader:  how many ring out at peak — and where they go
```

It is free inbox real estate and most senders waste it. In a plain-text-only send, the first line
of the body becomes the preview — so the first line has to work twice.

## The opener

One job: prove in one line that this is about **them and their operation**.

| Pattern | Example |
|---|---|
| Operations frame | "I'm writing about how [company] handles incoming requests." |
| Question about their process | "When the desk is closed, what happens to the calls that go unanswered?" |
| Observed pattern | "Something I keep seeing in clinics in [city]: …" |
| Trigger | "Saw you're hiring three more schedulers — is the queue the reason?" |
| Referral | "[Name] mentioned you run admissions here." |

Never open with: who you are · what your company does · "hope you're well" · "I'll be brief" · a
compliment about their website · "I came across your profile".

The operations frame does double duty. In the audited campaign it was the fix for the most
expensive failure of the whole account: a customer-support inbox replying to a B2B sales email as
if a *customer* had written in. One first line prevented it.

## The body

**Length: 50–125 words.** Under 50 there is no room for a real problem statement plus a product
line; over ~125 the ask gets buried. Count the *rendered* length — merge tags expand.

**The problem** must be a scene, not a category. "Every missed ring is an appointment walking away"
beats "operational inefficiency in your intake funnel" — one you can picture, one you skim past.

**The product line** — one plain sentence: what it is, what it does, and, when the distinction
matters, *how*. The test: strip your brand name. Does a stranger still learn what they'd be buying?

Say what it **does**, not only what it replaces. In the audited campaign the copy said the agent
"answers and books", which read as a dumb phone menu; adding that it **understands what the person
needs** changed how the entire offer landed. Find your equivalent clause — the one that separates
you from the cheap version of you.

**Every email stands alone.** If this were the only one they read, would they know what it is and
what it does? Roughly 60% of that account's follow-ups failed this test before it was fixed: they
were "checking in" messages that never restated the offer.

## The ask

One. The lowest-friction one that still qualifies.

| Friction | Ask | Use at |
|---|---|---|
| lowest | "Does it make sense to look at this?" | touches 0–1, always |
| low | "Is this something you handle, or should I ask someone else?" | touch 3+, doubles as a referral ask |
| low | "Want me to send how it'd work for you?" | after any engagement |
| medium | "Worth 15 minutes?" | touch 2+, once the offer is understood |
| high | a calendar link | only after they engaged |

Ask about the **thing**, not their feelings: "does it make sense to look at this" outperforms "are
you interested". The best asks make **no** and **not me** useful answers too — all three replies
tell you something, and all three end the ambiguity.

Never: "let me know if you're interested" (makes the reader do the framing), two asks in one email,
or a calendar link in touch 0.

## Formatting

- **Plain text that looks typed by a person.** No banners, no images, no brochure layout, no
  tracked links in the first touches. Consider sending plain-text-only for cold outreach: it is
  frequently the highest-deliverability choice, at the cost of open/click numbers you should not
  be optimizing on anyway.
- **If you send HTML, the plain-text part must carry the whole message.** A stub `text` part
  alongside a full HTML body is one of the clearest markers separating campaigns that work from
  campaigns that don't.
- **Zero or one link.** None in the first two touches if you can avoid it.
- **No attachments**, ever, in cold outreach.
- **No signature block in the body** if your sending tool appends one — end on the question.
- **Short paragraphs**, one idea each. Three or four of them.

## Merge tags

Two rules that matter more than the rest:

1. **Give every tag a fallback.** In Norbelys a bare `{{tag}}` with no `| default:` is a hard render
   error and the email is silently skipped — see the `norbelys-campaigns` skill,
   `references/merge-tags.md`.
2. **Check coverage before you build a tag into the opening line.** A field present on 40% of the
   list means 60% of your openings fall back to the generic phrase — fine if the generic phrase
   reads well, fatal if it doesn't. Render it and read it.

Name the company **once**, in the opening. Never in the CTA.
