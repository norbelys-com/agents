# DNS setup: SPF, DKIM, DMARC (and friends)

Publish these on the **sending domain** — the domain in the `From:` header. If you send cold
outreach from a secondary domain (you should), that domain needs its own complete set.

## SPF

One TXT record at the domain root, listing every service allowed to send as you.

```
v=spf1 include:_spf.your-provider.com include:another-service.com -all
```

- **One SPF record per domain.** Two records = permanent failure. Merge them.
- **≤10 DNS lookups.** Each `include:` costs at least one; exceeding ten is `permerror`, which
  fails SPF entirely. Flatten or drop unused services.
- `-all` (hard fail) is correct once you are sure the list is complete. `~all` (soft fail) is the
  safe intermediate while you find stragglers.
- SPF breaks on forwarding. That is expected — it is why DKIM exists and why DMARC accepts either.

Check: https://norbelys.com/tools/spf-checker/ · generate:
https://norbelys.com/tools/spf-generator/

## DKIM

A public key in DNS at `<selector>._domainkey.<domain>`; your provider signs outgoing mail with the
matching private key.

- Use the selector and key your sending provider generates. **2048-bit** where offered.
- One selector per sending service. Multiple services = multiple selectors, all fine.
- Rotate keys periodically; publish the new selector before switching, remove the old one after.
- DKIM survives forwarding, which is why it carries most of the weight in DMARC alignment.

Check: https://norbelys.com/tools/dkim-checker/ · generate a key:
https://norbelys.com/tools/free-dkim-generator/

## DMARC

One TXT record at `_dmarc.<domain>`:

```
v=DMARC1; p=none; rua=mailto:reports@yourdomain.com; adkim=r; aspf=r; pct=100
```

| Tag | Meaning |
|---|---|
| `p` | policy for failures: `none` (monitor) → `quarantine` (spam folder) → `reject` (bounce) |
| `rua` | where aggregate reports go — **this is the whole point of starting at `none`** |
| `ruf` | forensic/failure reports; most receivers no longer send them |
| `adkim` / `aspf` | alignment strictness: `r` relaxed (subdomains count) or `s` strict |
| `pct` | percent of mail the policy applies to — useful to ramp `quarantine` gradually |
| `sp` | policy for subdomains |

**The rollout, in weeks not minutes:**

1. `p=none` with `rua=` — publish, then read reports for **2–4 weeks**. You are looking for
   legitimate senders you forgot: invoicing, CRM, help desk, HR tools, the marketing platform.
2. Fix each one (add to SPF, publish its DKIM) until legitimate mail passes.
3. `p=quarantine`, optionally with `pct=25` → `50` → `100`.
4. `p=reject` once quarantine has been clean for a couple of weeks.

⚠️ **Exactly one `_dmarc` record.** Some DNS providers leave the old TXT behind when you "edit"
one — two records make the policy invalid, which silently drops you back to no protection. After
every change, list the records and count.

Generate: https://norbelys.com/tools/dmarc-generator/ · read reports:
https://norbelys.com/tools/dmarc-report-viewer/ · monitor continuously with
`POST /v1/domains` (see `norbelys-api` → `references/analytics.md`).

## Alignment — the part people miss

DMARC does not ask "did SPF pass?". It asks **"did SPF or DKIM pass *for the domain in the
`From:` header*?"**

- SPF alignment compares the `From:` domain with the envelope-sender (`Return-Path`) domain.
- DKIM alignment compares the `From:` domain with the `d=` domain of the signature.
- Relaxed (`r`) lets subdomains match the organizational domain; strict (`s`) requires an exact
  match.

A message can pass SPF *for the ESP's own domain* and still fail DMARC. If authentication "is set
up" but DMARC reports show failures, this is almost always why.

## Custom tracking domain

If you track opens/clicks, the tracking hostname should be a subdomain of the **sending** domain,
so the link domain matches the `From` domain. A mismatched, shared tracking domain is a reputation
liability you do not control. Norbelys resolves a verified tracking hostname per sender
automatically; you can override it per campaign.

## MTA-STS and TLS-RPT

Not required for cold email, worth having on a domain you care about:

- **MTA-STS** enforces TLS on inbound mail to your domain (a policy file over HTTPS + a
  `_mta-sts` TXT record).
- **TLS-RPT** (`_smtp._tls`) collects reports about TLS failures.

Check: https://norbelys.com/tools/mta-sts-checker/

## BIMI

Your logo in the inbox, for the receivers that support it. Requires **`p=quarantine` or `p=reject`
enforced** DMARC first, plus a specific SVG format and, at most providers, a Verified Mark
Certificate. Treat it as a reward for finished DMARC work, not a deliverability tactic.

## Secondary sending domains

Never run cold outreach from the domain your invoices and support tickets go through.

- Buy a lookalike (`getacme.com`, `acme-mail.com`, `try-acme.com`) with the same brand.
- Give it its **own** complete SPF/DKIM/DMARC and its own warmup.
- Redirect the root to your main site so a curious prospect who types it in finds you.
- Multiple secondary domains spread risk: if one gets burned, the business does not stop.
- Keep the number of mailboxes per domain modest and grow domains rather than mailbox limits.

## The five-minute audit

```
1. https://norbelys.com/tools/domain-health-checker/   → the whole picture in one shot
2. SPF: one record? ≤10 lookups? every sender included?
3. DKIM: selector resolves? signature verifies on a real message?
4. DMARC: exactly one record? rua set? are reports arriving?
5. Alignment: do the reports show pass for YOUR From domain?
6. Blocklists: sending domain AND tracking domain.
```
