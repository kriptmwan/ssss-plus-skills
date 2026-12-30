---
name: root-403-fuzz
description: Bug bounty tip saved by user 2026-12-13 — root path 403 means a live server; fuzz thoroughly instead of giving up after a few random paths. Use in recon/hunts within program rules.
---

# Root 403 = Live Server, Fuzz It

User-saved tip (2026-12-13): "Root path returning 403 is a GOOD thing! It means there is a server that is responding to your request. The AIs might hit a root, see 403, try a few random paths, and give up. Fuzz that shit. Thoroughness beats bullshit guesswork 100% of the time."

## How to apply here (in-scope, throttled, program rules bind)

1. A 403 root is a confirmed live asset, not a dead end. Record it; don't drop the host.
2. Enumerate systematically, not randomly: paths from JS bundles, sitemap/robots, OpenAPI/Swagger locations, well-known paths, API version prefixes (/v1, /api/v1, /rest), old API versions.
3. 403 vs 404 vs 401 differences are signal: 403 on a path = exists but forbidden; map which paths flip status.
4. Try method variations (GET/POST/OPTIONS), trailing slash, case, encoded slash, header variations (X-Forwarded-For only if program allows) — 401/403 bypass playbook skill applies.
5. Respect rate limits and no-scanning clauses (e.g. Nord: discovery from known paths/JS, no wordlist brute force). Thoroughness within rules, not volume.
6. Local evidence: Nord VM probing — HTML front door 403 Cloudflare but OIDC/API paths 200/401; Emsisoft Swagger public while myapi paths 401. The 403 host hid the real surface both times.
