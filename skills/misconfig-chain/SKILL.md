---
name: misconfig-chain
description: Bug bounty tip saved by user 2026-12-13 — simple misconfiguration chains to Critical (directory listing → configs → internal hosts → SSRF → traversal → internal admin API → secrets). Follow the chain, don't stop at first bug.
---

# Misconfiguration Chain to Critical

User-saved tip (2026-12-13): sometimes a simple misconfiguration leads to a Critical finding. Chain: Directory Listing → Exposed Configs → Internal Host Discovery → SSRF → Path Traversal → Internal Admin API → Secrets Exposure. Don't stop at the first bug. Follow the chain.

## How to apply here (in-scope, throttled)

1. Any low misconfig (directory listing, exposed config/backup, debug endpoint) is step 1, not the report. Ask what it reveals: internal hostnames, IPs, paths, credentials structure, admin routes.
2. Configs → internal host discovery: hostnames in configs become SSRF targets (only if SSRF surface exists in scope; respect program SSRF rules, no cloud metadata unless explicitly allowed).
3. SSRF → reach internal admin API; path traversal → read files outside webroot (own/test files first, minimal proof).
4. Each step: minimal proof, own data, stop before mass exfiltration; document the full path with request/response pairs.
5. Report the chain as one finding with end impact (secrets/admin), severity from final step, not the first.
6. Pairs with bug-chaining-mindset (keep lows as pieces) and lead-revisit (push to verdict).
