# Merge tags: Liquid + spintax

Norbelys renders every email per recipient with **LiquidJS plus spintax**. Get this wrong and mail
does not go out — so read the hard rule first.

## 🔴 The hard rule

A **bare `{{tag}}` with no filter**, whose value is empty for that person, is a **render error**,
and that email is **SKIPPED** — not sent with a blank, not sent with the tag visible. It silently
does not go out.

```liquid
Hi {{firstname}},                              ❌ skips the send for anyone with no first name
Hi {{ firstname | default: 'there' }},         ✅ always renders
```

**Give every tag a `| default:`.** Three exemptions, and only three:

1. `sender.*` — system-owned, always present.
2. Any tag that already carries a filter (`| upcase`, `| titlecase`, …) — a filter makes it safe.
3. Any tag **inside** a `{% if %}` / `{% unless %}` block — the conditional is your explicit guard.

Use **single quotes** inside tags: `default: 'your company'`. A double quote terminates the JSON
string when copy travels through an API payload or a model stream, and typographic quotes
(`“ ” ‘ ’`) make Liquid fail to parse.

## The available tags

**System fields** (always available, empty when the person lacks them):

| Tag | Person field |
|---|---|
| `{{firstname}}` | `givenName` |
| `{{lastname}}` | `familyName` |
| `{{email}}` | `email` |
| `{{telephone}}` | `telephone` |

⚠️ `{{givenName}}` does **not** resolve — the tag is `{{firstname}}`. The tag name is the field's
`code`, not the API property name.

**Custom fields** — by their `code`, un-namespaced: `{{company}}`, `{{city}}`, `{{industry}}`. The
code you chose when creating the field *is* the merge tag.

**System namespaces**

| Tag | Value |
|---|---|
| `{{sender.name}}` / `{{sender.email}}` | the sending mailbox's own identity |
| `{{unsubscribeUrl}}` | this send's one-click opt-out URL — only present when `addUnsubscribe: true` |
| `{{tracking.host}}` / `{{tracking.baseUrl}}` | the verified tracking hostname this send resolved to |

Custom fields cannot shadow these: the system namespaces are applied last.

## Filters

Every LiquidJS built-in works — `default`, `upcase`, `downcase`, `capitalize`, `strip`, `truncate`,
`split`, `first`, `last`, `replace`, `size`, … — plus one Norbelys addition:

**`titlecase`** — the one case filter Liquid lacks. CRM data arrives SHOUTING
(`"NORTH VALLEY MEDICAL GROUP LTD"`); `titlecase` makes it human (`"North Valley Medical Group
Ltd"`). It is purely mechanical: no dictionaries, no stripping of legal suffixes.

Order matters — put `default` **last** so an empty value still falls back:

```liquid
{{ company | titlecase | default: 'your company' }}     ✅
{{ company | default: 'your company' | titlecase }}      ⚠️ works, but title-cases your fallback too
```

## Spintax

`{option a|option b|option c}` picks one option per recipient, deterministically (same person →
same choice, so a resend is stable). Nestable. It runs **before** Liquid, and Liquid regions are
protected — so spintax inside and around tags is safe.

```liquid
{Hi|Hello|Hey} — {a quick question|something I keep seeing} about {{ company | default: 'your team' }}
```

Why it matters: it makes each send textually unique, which helps deliverability on volume. Why to
use it sparingly: three spins in one paragraph produce combinations you never read. Spin greetings
and connectives; do not spin the value proposition.

## Conditionals

```liquid
{% if company %}I saw {{ company }} is hiring in {{ city | default: 'your area' }}.{% else %}I came across your team.{% endif %}
```

Tags inside a conditional do not need a `default` — the `{% if %}` is the guard. Use conditionals
when coverage is partial and the two branches read naturally; use `default:` when a single generic
phrase works for everyone.

## Render order

1. **Spintax** expands (Liquid regions masked and restored).
2. **Liquid variables** resolve, with filters.
3. **Liquid conditionals** evaluate.
4. Tracking rewrites, footer and the RFC 8058 unsubscribe block are injected **last** — you do not
   need to place them, though you may put `{{unsubscribeUrl}}` where you want the visible opt-out.
5. The sender's `signatureHtml` is rendered with the **same variables and seed**, so
   `{{sender.name}}` and merge tags work in the signature too.

Preview and the real send use the identical engine, so what you see in a test send is what ships.

## Validation

`programs.create` / `programs.update` validate every step's content **at save time** and return a
precise `400` before anything is stored: broken Liquid, a mistyped filter, or a bare `{{tag}}`
without a `| default:`. If a write is rejected with `invalid_param` pointing at
`steps.N.variants.M.content.*`, read the `param` path — it names the exact arm and field.

Send-time rendering is deliberately more lenient than save-time validation (a cosmetic problem must
never drop an email that is already in flight), but the missing-default rule is enforced in both.

## Patterns worth stealing

**Personalize only where coverage is real.** Check before you build a tag into the opening line:

```bash
# what fraction of the segment actually has `company`?
GET /v1/people?segmentId=seg_…&filter=…{"field":"company","op":"exists"}…&limit=1   # → total
```

A field present on 40% of the list means 60% of your openings fall back to the generic phrase.
That is fine if the generic phrase reads well — test it by rendering it.

**Name the company once.** In the opening line, never again in the CTA. Twice reads like a mail
merge, which is exactly what you are trying not to sound like.

**Per-domain links, no infrastructure:**

```liquid
https://{{ sender.email | split: '@' | last }}/resource
```

Each mailbox links to its own domain, so the `From` domain and the link domain match — a
deliverability signal receivers do look at.

**A safe default per tag type:**

| Tag | Fallback |
|---|---|
| `firstname` | `'there'` |
| `company` / `company_name` | `'your company'` (or something true for the whole segment: `'your clinic'`) |
| `city` | `'your city'` |
| `industry` | `'your industry'` |
| `jobtitle` / `role` | `'your role'` |
| `lastname` | `''` |

## Checklist before saving copy

- [ ] every bare tag has `| default:` (or lives inside `{% if %}`, or is `sender.*`)
- [ ] single quotes inside every tag; no curly/typographic quotes anywhere in a tag
- [ ] tag names are field **codes** (`firstname`, not `givenName`)
- [ ] `titlecase` applied to any CRM text that arrives uppercased
- [ ] the company name appears at most once
- [ ] spintax does not spin the value proposition
- [ ] a test send to a real inbox rendered correctly — including the signature and the footer
