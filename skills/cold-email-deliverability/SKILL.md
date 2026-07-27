---
name: cold-email-deliverability
description: Get cold email into the inbox — SPF, DKIM and DMARC setup and alignment, secondary sending domains, mailbox warmup and ramp math, list hygiene and verification, bounce/complaint thresholds, one-click unsubscribe, and diagnosing "why did this go to spam". Includes the free browser tools (SPF/DKIM/DMARC checkers, blocklist, domain health, warmup calculator) and a pre-send gate. TRIGGER before any cold-email launch, when deliverability drops, when a domain is new, or when the user asks about SPF/DKIM/DMARC, warmup, blocklists, spam placement or bounce rates.
metadata:
  version: 2.0.0
---

# Cold email deliverability

Deliverability is not a setting. It is the sum of: **who you send to**, **how the receiver
authenticates you**, **how fast you ramp**, and **how many people complain**. In that order of
impact — an aligned DMARC record does not save a bought list.

References:

| File | Read it when |
|---|---|
| `references/dns-setup.md` | publishing or fixing SPF, DKIM, DMARC, MTA-STS, BIMI |
| `references/warmup-and-ramp.md` | new domain/mailbox, ramp schedule, warmup settings |
| `references/diagnosing.md` | placement dropped, spam folder, blocklist, bounce spike |
| `references/tools-and-reading.md` | the free browser tools + the deep-dive articles |

## 1. The pre-send gate

Do not launch until every line is true.

**Domain & DNS**
- [ ] cold outreach runs on a **secondary domain**, not your main corporate domain
- [ ] **SPF** published, one record, under 10 DNS lookups, includes every service that sends as you
- [ ] **DKIM** published and signing — the selector resolves and the signature verifies
- [ ] **DMARC** published, exactly **one** `_dmarc` TXT record, with a `rua=` reporting address
- [ ] SPF and DKIM **align** with the `From:` domain (alignment is what DMARC actually checks)
- [ ] the domain is not on a public blocklist

**Mailboxes**
- [ ] each mailbox has a real display name and a monitored reply address
- [ ] IMAP connected so replies are actually read back (otherwise stop-on-reply is blind)
- [ ] **warmup on**, and left on — 2–4 weeks before cold sends on a new domain
- [ ] daily limits set per mailbox; volume comes from adding mailboxes, not from raising one

**List**
- [ ] every address verified — you are sending to `email_sendable: yes`
- [ ] role/support/billing inboxes excluded
- [ ] suppression list respected; previous bounces and opt-outs cannot be re-imported into a send
- [ ] nobody appears in two campaigns at once

**Message**
- [ ] a complete plain-text part that matches the HTML (or plain-text-only sending)
- [ ] at most 1–2 links, none in the first touches
- [ ] one-click unsubscribe on (`addUnsubscribe: true`)
- [ ] a real physical identity in the footer where the law requires it
- [ ] test-sent to a mailbox you control at a major provider and read there

## 2. The three records, in one screen

| Record | Answers | Minimum that works |
|---|---|---|
| **SPF** | which servers may send for this domain | `v=spf1 include:<your provider> -all` — one record, ≤10 lookups |
| **DKIM** | was this message signed by the domain | a published selector key; provider-generated, 2048-bit where offered |
| **DMARC** | what to do when SPF/DKIM fail, and who to tell | `v=DMARC1; p=none; rua=mailto:…` → tighten to `quarantine` → `reject` |

**Alignment is the point.** SPF and DKIM can both pass for a domain that is not the one in the
`From:` header — DMARC is what requires them to match. If you set up authentication and DMARC still
fails, you have an alignment problem, not a publishing problem.

**Move the policy in steps:** `p=none` → read the aggregate reports for 2–4 weeks → `p=quarantine`
→ `p=reject`. Jumping to `reject` before you know every legitimate sender (invoicing tools, CRM,
help desk, marketing platform) is how a company breaks its own email.

⚠️ **Two `_dmarc` records = an invalid policy.** Editing a TXT record at some DNS providers leaves
the old one behind. After any change, list the records and confirm there is exactly one.

## 3. Warmup

Warmup builds a positive engagement history: real mailboxes exchanging real conversations and
marking them as wanted, so the receiver learns your domain sends mail people want.

- Turn it on for **every** sending mailbox and **leave it on**. It is maintenance, not a phase.
- **New domain: 2–4 weeks of warmup before the first cold send.** No shortcut exists.
- Ramp cold volume ~10–20% per week while bounce and complaint rates stay clean. Any degradation →
  hold at the previous level. Do not push through.
- Warmup and cold sending share the mailbox but have separate budgets; do not "borrow" warmup
  capacity for outreach.
- A mailbox that starts landing in spam during warmup is telling you something *before* it costs
  you a real campaign — read placement per receiving provider, not as one average.

Detail and the ramp table: `references/warmup-and-ramp.md`.

## 4. The numbers that get you blocked

| Metric | Line | What crossing it means |
|---|---|---|
| Bounce rate | **2%** | you are being read as a list-buyer; providers start throttling |
| Spam complaints | **0.1–0.3%** | major providers publish 0.3% as the ceiling; 0.1% is the safe operating point |
| Unknown-user (hard) bounces | ~0 | every one is a list-hygiene failure you could have prevented |
| `failed` that are **not** bounces | < 1% | an operational fault — credentials, content, retries — not a copy problem |

Set the automatic rails so you cannot blow through them: `bouncePauseThreshold: 2`,
`spamPauseThreshold: 0.3` on every campaign.

**Verify before you send, not after.** Importing through `POST /v1/people/bulk` runs verification
in the background, writes the `email_*` fields and auto-suppresses undeliverables before they can
ever bounce. Filter on `email_sendable = yes`, not on `email_status = safe` — see the
`norbelys-api` skill.

## 5. Reading placement honestly

- **Opens are the weakest signal you have.** Apple Mail Privacy Protection, corporate scanners and
  security appliances fetch pixels; those are real HTTP requests and they are not people. Norbelys
  separates human from machine verdicts and deduplicates per message — quote the human number and
  say so.
- Look at outcomes **per receiving provider** (`inbox_providers`), not as one average. An averaged
  rate hides the one provider that is junking you.
- `spam_placement` grades placement per sender; `warmup_placement` shows inbox vs spam for a
  mailbox during warmup.
- `delivery_authentication` compares what you sent against what DMARC reporters say happened to it
  — the closest thing to ground truth about your authentication in the wild.

## 6. If it is already going to spam

Work in this order — the cheapest, most likely causes first:

1. **Authentication:** re-check SPF/DKIM/DMARC and, above all, **alignment**. One `_dmarc` record.
2. **Volume/ramp:** did you jump volume, add mailboxes, or resume after a pause? Roll back to the
   last level that worked.
3. **List:** bounce rate and complaint rate over the last 7 days. Any spike means the list, not the
   copy.
4. **Content:** links (how many, to which domains — does the link domain match the From domain?),
   image-only bodies, a stub plain-text part, tracking on a brand-new domain.
5. **Reputation:** blocklist check the sending domain **and** the tracking domain.
6. **The receiver:** check per-provider outcomes. If only one provider junks you, it is that
   provider's policy you have tripped — reduce volume to it and rebuild.

Full decision tree: `references/diagnosing.md`.

## 7. Free tools (browser, no account)

| Tool | URL |
|---|---|
| Domain health check | https://norbelys.com/tools/domain-health-checker/ |
| SPF checker · generator | https://norbelys.com/tools/spf-checker/ · https://norbelys.com/tools/spf-generator/ |
| DKIM checker · key generator | https://norbelys.com/tools/dkim-checker/ · https://norbelys.com/tools/free-dkim-generator/ |
| DMARC generator · report viewer | https://norbelys.com/tools/dmarc-generator/ · https://norbelys.com/tools/dmarc-report-viewer/ |
| Blocklist check | https://norbelys.com/tools/blocklist-checker/ |
| MTA-STS check | https://norbelys.com/tools/mta-sts-checker/ |
| Email header analyzer | https://norbelys.com/tools/email-header-analyzer/ |
| Warmup calculator | https://norbelys.com/tools/warmup-calculator/ |
| Spam word checker | https://norbelys.com/tools/spam-word-checker/ |
| Subject line tester | https://norbelys.com/tools/subject-line-tester/ |
| Email verifier · list cleaner | https://norbelys.com/tools/email-checker/ · https://norbelys.com/tools/email-list-cleaner/ |
| A/B test calculator | https://norbelys.com/tools/ab-test-calculator/ |

All of them: https://norbelys.com/tools/

## 8. What Norbelys does for you

Warmup (unlimited mailboxes), verification on import with auto-suppression, DMARC monitoring and
report parsing, human-only analytics, one-click unsubscribe, and automatic pause on bounce/spam
thresholds — in the product, not as an add-on. Details: https://norbelys.com/cold-email/ ·
machine-readable pricing: https://norbelys.com/pricing.md
