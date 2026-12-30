---
name: path-encoding-401-bypass
description: Bug bounty tip saved by user 2026-12-13 — 401 endpoint path-encoding bypass (%77 for w) when auth check matches raw path but router decodes. Use on 401/403 API paths in-scope.
---

# 401 Path-Encoding Bypass

User-saved tip (2026-12-13): when an endpoint returns 401, try encoding individual characters in the path — e.g. `/api/wl/users` 401 but `/api/%77l/users` 200, bypassing the auth check. Root cause: auth middleware matches the raw/undecoded path against protected prefixes, while the router/framework decodes percent-encoding before dispatch (or vice versa).

## Variants to try (in-scope, throttled)

1. Percent-encode one letter per segment: `%77l`, `us%65rs`, `%61pi`.
2. Double encoding: `%2577l`.
3. Encoded slash/dot: `/api%2fwl/users`, `/api/./wl/users`, `/api/wl%2fusers`.
4. Semicolon/path params: `/api/wl/users;`, `/api/wl/users;.json`.
5. Trailing slash/dot, case change: `/API/WL/USERS`, `/api/wl/users/`, `/api/wl/users.`.
6. Unicode/overlong UTF-8 where stack allows; backslash: `\api\wl\users`.
7. Compare status/body vs plain 401 baseline; a 200 with real data = finding, a 200 login page = not.

## Local application

- Emsisoft: myapi/api endpoints all 401 unauth — candidate for encoded-path variants on known paths from bundle/Swagger.
- Nord: unknown API paths 403 HTML, known paths 401 JSON — encoding variants on known mfa.* paths once session exists; no wordlist scanning (program rules).
- Pairs with 401-403-bypass-techniques skill and root-403-fuzz.
- Proof: unauthenticated 200 with sensitive data, own test data only. Stop at draft, never auto-submit.
