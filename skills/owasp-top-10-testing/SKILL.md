---
name: owasp-top-10-testing
description: "OWASP Top 10 (web + API) as a bounty triage router, not a checklist report: map each category to money impact, test order, validation, kill criteria. No Docker/Strix CLI/scanner unless policy allows. Subordinate to official scope, SSS+, bug-bounty-playbook, strix-vuln-playbooks. IDOR/BOLA/ATO under $500 skip, Solidity under $500 gas."
---

# OWASP Top 10 Testing — Bounty Router

Checklist categories are hypotheses, not findings. Report only
reproduced impact. Official scope wins; own accounts; draft-only.

| Category | Bounty angle | Kill if |
|---|---|---|
| Broken Access Control / BOLA | cross-tenant data, priv-esc, export/invoice | self-only, <$500, public data |
| Crypto failures | token/session predictability, key exposure | theoretical, needs MITM position |
| Injection (SQLi/SSTI/cmd) | RCE/data extraction, stop at proof | scanner-only, no differential |
| Insecure design / business logic | balance/plan/coupon/race, negative amount | server recalculates, rollback |
| Security misconfig | exposed admin/debug/storage with data | headers-only, info disclosure receh |
| Vulnerable components | confirmed version + in-scope exploit path | version banner only |
| Auth failures | ATO own-account chain, reset/OTP flaws | rate-limit-only soft guardrail |
| Integrity failures | update/deserialization/upload to code exec | needs admin/signing key |
| Logging/monitoring | rarely payable alone | standalone = skip |
| SSRF | internal metadata/service impact, own callback | blind no-impact, out-of-scope host |

API add-ons: mass assignment, excessive data exposure in response,
unrestricted resource consumption (only if payable), improper
inventory/shadow API (verify in-scope first, dataset != permission).

## Order
RCE/injection/auth-bypass > access control >=$500 > business
logic money > SSRF impact > stored XSS fresh feature > rest.
Validate 2-3x, persistent state, adversarial triage, explicit
LANJUT/SKIP recommendation every result.
