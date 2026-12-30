---
name: strix-vuln-playbooks
description: "Clean-room router for Strix-style vulnerability playbooks (IDOR/BOLA, SSRF, SQLi, auth bypass/JWT, race conditions, business logic, mass assignment, RCE chains), recreated 30 Dec 2026 from studying the official Strix skills catalog at usestrix/strix (Apache-2.0; attribution preserved, no payload text copied verbatim). Use when hunting an in-scope bug-bounty target and you need per-class methodology, validation, and kill criteria. Subordinate to official program scope/rules, SSS+ Elite, SOUL.md, bug-bounty-playbook, and hexbrain-history-intel; own test accounts only; draft-only until user gases submit; IDOR/BOLA/ATO under $500 skip, Solidity under $500 still gas."
sources: "Strix official skills docs https://github.com/usestrix/strix/blob/main/docs/advanced/skills.mdx studied 30 Dec 2026; repo usestrix/strix Apache-2.0 (preserve copyright/notice, state changes if redistributing). This file is an original paraphrase/router, not a copy of Strix skill files."
license_note: "Upstream Apache-2.0. Attribution: Strix / usestrix. Changes: condensed into a scope-first router aligned to SSS+ and user thresholds; payloads omitted, validation/kill criteria added."
---

# Strix Vuln Playbooks — Clean-Room Router

Strix's idea, in our words: a generalist agent with a specialist
playbook per vulnerability class beats a generalist alone. Each
playbook = attack surface + methodology + bypass categories +
validation. This skill routes to the right class, in the right
order, with proof standards — it does not vendor Strix payloads.

## Authority order

1. Official program scope/rules win absolutely. Scanner, sqlmap,
   parallel/race traffic, SSRF callbacks: only if policy ALLOWs.
   Rate limits in policy are hard caps.
2. SSS+ Elite + SOUL.md + bug-bounty-playbook next. One-account
   conclusive proof first, then two-account differential.
3. hexbrain-history-intel before hunting: history-check and
   anti-duplicate verdict before burning quota/slot.
4. This router last: class methodology only.

Hard bans (always): metadata/localhost/private internal endpoints
(any encoding), other users' data, DoS/high volume, brute force,
executing third-party payloads, submit without user gas.

## Router: pick max 3 classes per session

Map feature -> class:
- Object IDs in URL/body/export/invoice/presigned -> IDOR/BOLA
- URL fetch, webhook, import-from-URL, PDF/image render -> SSRF
- Search/filter/sort/report params -> SQLi (usually kill fast)
- Login/reset/OTP/JWT/OAuth/session -> Auth bypass
- Coupon/balance/quota/redeem/transfer -> Race + business logic
- Profile/org/plan update bodies -> Mass assignment
- Upload/template/deserialization/AI tools -> RCE chain (user focus)

Existing local skills to load per class (do not duplicate):
hunt-idor, api-authorization-and-bola, hunt-ssrf,
ssrf-server-side-request-forgery, hunt-sqli, sqli-sql-injection,
hunt-auth-bypass, api-auth-and-jwt-abuse, hunt-race-condition,
race-condition, plus RCE skills for chains.

## Per-class playbook (condensed)

### IDOR / BOLA
Surface: new features first (export, invoice, presigned, bulk).
Method: own A object, own B session, swap only the object ref;
also function-level (admin action as member) and property-level
(hidden fields in response). Validate: B sees/acts on A's private
data persistently after refresh/relogin; public/on-chain data is
not a finding. Kill: session-scoped routes with no object handle,
generic 403/404, reward <$500 for IDOR/BOLA/ATO scope.

### SSRF
Surface: any server-side fetch of user-controlled URL/host.
Method: controlled callback receiver you own only; test scheme,
redirect-to-internal, DNS/parser differentials as categories.
Never probe metadata/private ranges. Validate: server (not your
browser) hits your receiver with identifying marker, repeatable.
Kill: client-side fetch only, allowlist holds, no callback.

### SQLi
Surface: params reaching queries, sort/order, search.
Method: boolean/time/error differentials with benign markers,
low volume, manual first; sqlmap only if policy allows automated
tooling. Validate: stable differential across 2-3 clean repeats,
no data extraction beyond minimum proof. Kill: WAF-only signal,
unstable timing, ORM-bound params with no differential.

### Auth bypass / JWT
Surface: reset token lifecycle, OTP limits (measured, low),
email change, session invalidation, JWT alg/kid/claim handling,
OAuth redirect/state/PKCE. Own accounts only.
Validate: persistent account-state change or session accepted
after it should die; documented-by-design behaviour = kill
(check FAQ/known issues first, cf. Kagi lesson).

### Race conditions / business logic
Surface: one-time redeem, balance/credit spend, quota, invite
accept, state transitions. Method: bounded parallelism on own
account/objects only, within policy rate cap; pre-state snapshot,
post-state ledger check. Validate: net gain/double-spend persists
in ledger after refresh; dust/rounding without net profit = kill.

### Mass assignment / parameter tampering
Surface: plan/role/verified/quota/credits in update bodies.
Validate: privileged state persists and is usable after relogin.
Kill: field ignored, server recalculates, rollback on refresh.

## Validation standard (all classes)

- Repro 2-3x in clean sessions; differential A/B where relevant.
- Proof = persistent state change / server-side effect, not 200.
- Stop at minimum proof; cleanup markers; no exfiltration.
- Adversarial triage: write 3 strongest Invalid/Duplicate/
  Informational arguments; if one holds, kill the candidate.
- Score only after passing triage; NO_FINDING is success.
- Every result ends with recommendation: LANJUT or SKIP.

## Strix catalog reference (studied, not copied)

Official categories: vulnerabilities (authentication_jwt, idor,
sql_injection, xss, ssrf, csrf, xxe, rce, business_logic,
race_conditions, path_traversal_lfi_rfi, open_redirect,
mass_assignment, insecure_file_uploads, information_disclosure,
subdomain_takeover, broken_function_level_authorization),
frameworks (fastapi, nextjs), technologies (supabase, firebase),
protocols (graphql), recon (asset_discovery, internal_network),
tooling (nmap, nuclei, httpx, ffuf, subfinder, naabu, katana,
sqlmap). Skill files live in strix/skills/<category>/<name>.md;
agents load up to 5 per subtask; custom skills via --skills-dir.
Do not run Strix scanner against a target unless policy ALLOWs
automated tooling and user gases it.
