---
name: web-app-penetration-testing
description: "Manual web-app penetration testing for in-scope bug bounty: scope lock, mapping, one-account-first order, RCE/XSS/auth/business-logic focus, validation and kill criteria. No Docker, no Strix CLI, no scanner unless policy allows. Subordinate to official scope, SSS+ Elite, SOUL.md, bug-bounty-playbook, strix-vuln-playbooks, hexbrain-history-intel. Own accounts only, draft-only, IDOR/BOLA/ATO under $500 skip."
---

# Web App Penetration Testing (Manual, No Docker)

## Authority
Official scope/rules > SSS+ > this skill. No Docker, no Strix CLI
(`*-with-strix` skills excluded by user 30 Dec 2026), no automated
scanner/brute/DoS unless policy explicitly ALLOWs. Rate cap = hard cap.
Own test accounts/data only. Draft-only until user gases submit.

## Flow
1. **Scope lock**: in/out assets, scanner rule, rate, reward table,
   IDOR/BOLA/ATO >=$500 gate, known issues, history-check
   (`hexbrain-history-intel`) before burning quota/slot.
2. **Map**: routes, roles, fresh features, upload/import/export,
   webhook/callback, template/render, admin/tenant boundaries,
   JS/API endpoints behind UI. Note RCE surface first: upload,
   SSTI/template, command/deserialization, SSRF-to-internal,
   auth bypass chain.
3. **One-account first** (user order): parameter tampering
   balance/plan/coupon/checkout -> mass assignment role/verified/
   quota -> own-account auth flaws -> stored XSS fresh feature ->
   BOLA only new features (export/invoice/presigned/bulk).
4. **Class playbooks**: route via `strix-vuln-playbooks`, max 3
   classes/session. Payloads = own safe markers, stop at proof.
5. **Validate**: repro 2-3x clean session, persistent state after
   refresh/relogin, differential own A/B only if needed, impact
   in money/data terms, adversarial triage 3 kill arguments.
6. **Kill**: self-only, scanner-only, theoretical, soft guardrail,
   duplicate/known, needs privileged role, dust/no net impact,
   INCOMPLETE/BLOCKED never labelled NO_FINDING.

## Output
Per target: scope, surface map, tests run, finding 0 or candidate
with repro, score, explicit recommendation LANJUT/SKIP.
Cash is $0 until payout proven; never sweeten.
