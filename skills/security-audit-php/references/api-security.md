<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security Reference (OWASP API Top 10 - 2025)

Detection patterns and prevention rules for each OWASP API category, primarily for PHP, plus GraphQL- and REST-specific concerns. Full vulnerable/secure PHP examples live in the detail files listed at the end; open them when writing or reviewing the actual fix.

## API1:2025 - Broken Object-Level Authorization (BOLA)

An endpoint accepts an object identifier from the client and fails to verify the authenticated user may access that object. The most prevalent and impactful API vulnerability.

Detection: resource IDs in routes (`/api/v1/orders/{id}`) without ownership checks; controllers calling `find($id)` / `findOneBy(['id' => $id])` unscoped to the current user; missing authorization middleware, voter, or policy on retrieval; sequential/predictable IDs inviting enumeration.

Fixes:

- Scope the query itself: `findOneBy(['id' => $id, 'userId' => $user->getId()])`, returning 404 when nothing matches so existence is not leaked.
- Or check explicitly: Symfony `denyAccessUnlessGranted('VIEW', $order)` with an `OrderVoter` supporting `VIEW`/`EDIT`/`DELETE` and granting only when `$subject->getOwner() === $user`; Laravel `OrderPolicy::view/update` returning `$user->id === $order->user_id`, enforced with `$this->authorize('view', $order)`.
- Best: a scoped repository (`ScopedOrderRepository`) that injects the entity manager and `Security`, throws `AccessDeniedException` when no user is authenticated, and always adds `'owner' => $user` to `find`/`findAll` — repository-level scoping removes the risk of forgetting a check on an individual endpoint.

## API2:2025 - Broken Authentication

APIs rely on tokens (JWT, API keys, OAuth2 bearer tokens), not session cookies. Weaknesses: missing expiration, weak generation, insecure storage, improper validation.

Detection: API keys in URL query parameters (they land in server/proxy logs, browser history, referer headers); missing or excessively long JWT `exp`; weak JWT secrets or the `none` algorithm; keys that never expire and cannot be rotated; no brute-force protection on auth endpoints; tokens not validated on every request.

Rules:

- Transmit keys in the `Authorization: Bearer …` header, never `$_GET['api_key']`.
- JWTs: short access TTL (example 900s / 15 minutes; refresh 604800s / 7 days), secret of at least 256 bits from a secure random source, claims `iss`, `sub`, `iat`, `nbf`, `exp`, and a `jti` (`bin2hex(random_bytes(16))`) for revocation. Pin the algorithm on decode: `JWT::decode($token, new Key($secret, 'HS256'))`.
- firebase/php-jwt nuance: on >=6.0 the `Key` object pins the algorithm, so `alg:none` forgery is not possible and the remaining faults in a token like `JWT::encode($payload, 'secret123', 'HS256')` with no `exp` are the missing expiry and guessable secret. On older libraries, or when the key argument is a plain string, the algorithm is not enforced and `alg:none` forgery works.
- Generate API keys with `bin2hex(random_bytes(32))` (256 bits), store only `hash('sha256', $apiKey)`. Never `md5(uniqid())` or `base64_encode($userId . ':' . time())`.

## API3:2025 - Broken Object Property Level Authorization

Combines mass assignment (accepting all request-body fields) and excessive data exposure (returning more than the client needs). Accept only known allowed fields; return only fields the client is authorized to see.

- Mass assignment, vulnerable: looping `$request->toArray()` into setters (attacker sends `{"role": "admin", "is_verified": true}`); Laravel model with no `$fillable`/`$guarded` plus `User::create($request->all())` (attacker sets `is_admin`).
- Mass assignment, secure: explicit allowlist (`['name', 'email', 'bio']`) applied field by field; Laravel `protected $fillable = ['name', 'email', 'bio']` with `role`, `is_admin`, `email_verified_at` not fillable.
- Excessive exposure, vulnerable: returning the whole model (`password_hash`, `internal_notes`, `ssn`).
- Excessive exposure, secure: a readonly DTO (`UserPublicDto` with `id`, `name`, `email`, `createdAt`, built by `fromEntity()`), or Symfony serialization groups — `user:read`/`user:admin` on `id`/`name`, `user:admin` only on `internalNotes`, `#[Groups([])]` on `passwordHash` so it never serializes; serialize with `['groups' => 'user:read']`.

## API4:2025 - Unrestricted Resource Consumption

No limits on request rates, payload sizes, pagination, or query complexity enables denial of service and resource exhaustion: large payloads, massive result sets, request floods.

Detection: no rate-limiting middleware; pagination without a maximum page size; no request body size limits; no query complexity/depth limits (especially GraphQL); expensive operations (search, export, report generation) without throttling.

Rules:

- Clamp pagination: `MAX_PAGE_SIZE = 100`, `DEFAULT_PAGE_SIZE = 20`, `page >= 1`, limit clamped to `[1, 100]`; return `data` plus `meta` (`page`, `limit`, `total`, `pages`). Unchecked `?limit=1000000` dumps the database.
- Rate limit per authenticated user ID, falling back to IP. Example middleware: 60 requests / 60 seconds, then 429 with `Retry-After` header and `retry_after` in the body, plus `X-RateLimit-Limit` / `X-RateLimit-Remaining` on responses. That example is a fixed-window cache counter (not a token bucket, despite its original label) and its get/set is not atomic — prefer a framework limiter or atomic store in production.
- Symfony `RateLimiterFactory` examples: fixed window 100/minute for `api`; sliding window 1000/hour for `api_search` (smoother distribution).

## API5:2025 - Broken Function-Level Authorization

Administrative or privileged endpoints reachable by regular users. APIs expose more surface than web UIs because admin routes are not hidden behind a UI element.

Detection: admin endpoints (`/api/admin/users`) without an admin role check; per-HTTP-method authorization not enforced (GET fine, DELETE must be restricted); reliance on client-side role checks or UI hiding; missing role/permission middleware on route groups.

Rules: put the role check on the route group — Symfony `#[Route('/api/admin')]` + `#[IsGranted('ROLE_ADMIN')]` on the controller class (list with `admin:read` group, delete returns 204), or per-method (`VIEW` voter for GET, `#[IsGranted('ROLE_ADMIN')]` for DELETE); Laravel `Route::middleware(['auth:sanctum', 'role:admin'])->prefix('admin')` for admin routes, with regular users' group simply not registering DELETE. A combined `GET|PUT|DELETE` handler with no admin check on DELETE is the vulnerable shape.

## API6:2025 - Unrestricted Access to Sensitive Business Flows

Registration, purchasing, coupon redemption, and password reset are sensitive to automated abuse even when each request is technically authorized. Protection requires business context and anti-automation measures.

Detection: high-value endpoints without CAPTCHA or proof-of-work; coupon/discount endpoints without per-user limits; registration without email-verification throttling; checkout without device fingerprinting or velocity checks; ticket/reservation systems open to scalping bots.

Secure coupon redemption, as the worked example: verify CAPTCHA token; rate limit to 5 attempts per user per hour (429 beyond); coupon must exist and be active; reject if a redemption already exists for this coupon+user; reject if total redemptions reach `maxRedemptions`; only then apply the discount. Checking only that the coupon is active is the vulnerable shape.

## API7:2025 - Server-Side Request Forgery (SSRF)

An endpoint accepts a URL from the client and requests it server-side without validation — especially dangerous in cloud environments where metadata endpoints expose credentials. For cloud metadata attacks, DNS rebinding, redirect bypasses, and secure URL validation patterns, see [modern-attacks.md](modern-attacks.md).

API-specific shapes: webhook registration persisting `callback_url` unchecked (attacker registers `http://169.254.169.254/latest/meta-data/`); avatar import doing `file_get_contents($url)` and returning the result base64-encoded. Fix: validate with an allowlist / internal-network block (`$urlValidator->isAllowedExternalUrl($url)`, 400 on failure) before persisting or fetching.

## API8:2025 - Security Misconfiguration

CORS misconfiguration, verbose errors, unnecessary HTTP methods, missing security headers, debug mode in production.

- CORS: `Access-Control-Allow-Origin: *` with credentials is rejected by browsers; the real vulnerable pattern is reflecting an arbitrary `Origin` header back with `Access-Control-Allow-Credentials: true`. Fix: explicit origin allowlist (e.g. `https://app.example.com`, `https://admin.example.com`); only allowlisted origins get the echoed origin, credentials, `Allow-Methods: GET, POST, PUT, DELETE, OPTIONS`, `Allow-Headers: Authorization, Content-Type`, `Max-Age: 86400`; answer `OPTIONS` with 204.
- Errors: never return exception message, trace, file, or last query in production. Log server-side with a correlation ID (`bin2hex(random_bytes(8))`); production returns a generic message plus `error_id` and 500; detailed trace only when environment is `dev`.
- Methods: a catch-all route accepts TRACE and anything else. Restrict per route (`methods: ['GET', 'PUT']`); everything else returns 405.
- Headers, even on JSON (full reference: [security-headers.md](security-headers.md)): `Content-Type: application/json; charset=utf-8`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store`, `Strict-Transport-Security: max-age=31536000; includeSubDomains`, `X-Frame-Options: DENY`.

## API9:2025 - Improper Inventory Management

Older API versions, shadow/undocumented endpoints, and debug endpoints create hidden attack surface. The same risk appears as REST versioning: patches applied only to the latest version while old versions stay reachable.

Detection: multiple versions live at once (`/api/v1/`, `/api/v2/`); older versions lacking fixes applied to newer ones (e.g. v1 with no rate limiting, no auth, sensitive fields while v2 is secured; an SQL-injection patch in v2 not backported to v1); security middleware or RBAC differing between versions; undocumented endpoints found by brute-force or documentation leaks; debug/test endpoints in production (`/api/debug`, `/api/test`, `/_profiler`, a `phpinfo()` route, a test login with hardcoded credentials returning a token); documentation out of sync with actual endpoints; staging/sandbox sharing production data.

Rules:

- Apply shared security middleware (authentication, rate limiting, CORS) to the whole `/api` group so every active version is covered, and patch all active versions.
- Deprecate explicitly: removed versions return 410 Gone with a migration-guide link; deprecated versions carry `Deprecation: true`, a `Sunset` date, and `Link: <…/v3>; rel="successor-version"` (the example `Sunset: Sat, 01 Jun 2025 00:00:00 GMT` in the detail file is a format example). Version is extracted from the path (`#/api/(v\d+)/#`).
- Gate debug/test routes behind the environment (`APP_ENV === 'dev'`, or Symfony `config/routes/dev/` loaded only in dev).

## API10:2025 - Unsafe Consumption of APIs

Data from third-party APIs is untrusted input: the provider can be compromised, return unexpected data, or be man-in-the-middled if TLS is not enforced.

Detection: third-party responses used without validation/sanitization; TLS certificate verification disabled (`'verify' => false`); no timeouts on outbound requests; responses rendered unescaped; deserialization without schema validation.

Secure consumption, payment example: `'verify' => true`, `'timeout' => 10`, `'connect_timeout' => 5`; reject non-200; decode with `JSON_THROW_ON_ERROR`; validate every field before use — status in `['success', 'failed', 'pending']`, transaction ID matching `/^[a-zA-Z0-9_-]{10,64}$/`, charged amount numeric and equal to the order total — then persist. Blindly setting status/transaction ID/charged amount from the response is the vulnerable shape.

## GraphQL-Specific Security

A single endpoint serving arbitrary query shapes amplifies several vectors.

- Introspection: `{ __schema { types { name fields { name type { name } } } } }` reveals every type, field, mutation, and argument. Disable in production (webonyx/graphql-php: `DocumentValidator::addRule(new DisableIntrospection())` when `APP_ENV === 'prod'`).
- Depth/complexity: nested `users { posts { comments { author { posts … } } } }` causes exponential load. Enforce `QueryDepth(7)` and `QueryComplexity(200)` merged into the default validation rules.
- Batching: multiple operations in one HTTP request bypass per-request rate limiting (e.g. a batch of login mutations trying many passwords). Cap batch size (example `MAX_BATCH_SIZE = 5`, 400 beyond). The middleware must read the PSR-7 body stream and rewind before and after so downstream handlers still see it; invalid JSON returns 400.
- Field suggestions: querying `pasword` can answer "Did you mean 'password_hash' or 'password_reset_token'?", leaking the schema even with introspection off. Strip the `Did you mean …?` tail from error messages with a custom error formatter (`FormattedError` + `setErrorFormatter`).
- N+1: a resolver loading each user's posts individually turns 100 users into 100 queries, and attackers craft queries to maximize it. Use the DataLoader pattern: batch IDs into one `IN (…)` query, group by author ID, return `Deferred` results, defaulting to an empty array.

## REST-Specific Security

Versioning is covered under API9. Two further concerns:

- Content-Type validation: without it, body parsing is ambiguous. PHP itself only parses `application/x-www-form-urlencoded` and `multipart/form-data` into `$_POST`; JSON/XML need manual or framework decoding, and a decoder that silently accepts `text/xml` can bring XXE or unexpected parser behaviour. Enforce strictly on `POST`/`PUT`/`PATCH`: allow only `application/json` (and the `; charset=utf-8` variant), reject the rest with 415.
- HATEOAS (Hypermedia as the Engine of Application State) abuse: response links let attackers map the API surface, and links built from request data (`$request->getUri()`, `getSchemeAndHttpHost()`) point to an attacker's domain when the Host header is spoofed. Build links from a configured base URL (`https://api.example.com` injected from config); include action links (e.g. `cancel`) only when the action is actually available, else `null`.

## Prevention Checklist

Authentication and authorization:

- [ ] Authentication on every endpoint, deny-by-default; object-level checks on every resource access (BOLA)
- [ ] Scoped queries filtering by the authenticated user at repository level
- [ ] Function-level role checks on admin/privileged endpoints
- [ ] Short-lived access tokens (15 minutes or less) with refresh-token rotation; token revocation (blacklist or short expiry + refresh)
- [ ] Keys/tokens from cryptographically secure random sources; API keys stored hashed, never plaintext
- [ ] Tokens via `Authorization` header, never URL query parameters; JWT algorithm enforced, `none` rejected

Input and output control:

- [ ] Allowlist of accepted request-body fields (mass assignment); DTOs or serialization groups for responses
- [ ] `Content-Type` validated, unexpected media types rejected with 415
- [ ] Maximum request body size at web server and application level
- [ ] Third-party API responses validated/sanitized before use; TLS verification on all outbound requests

Rate limiting and resource protection:

- [ ] Per-user and per-IP rate limiting everywhere; stricter on authentication, registration, password reset
- [ ] Maximum pagination size enforced (e.g. 100 per page); timeouts on outbound requests
- [ ] GraphQL query depth/complexity limits and batch-size limit

Security configuration:

- [ ] CORS explicit origin allowlist, never reflect arbitrary `Origin`
- [ ] Generic production errors, details logged server-side with correlation IDs
- [ ] HTTP methods restricted per endpoint, 405 otherwise; security headers on API responses (`nosniff`, `Cache-Control: no-store`, HSTS)
- [ ] GraphQL introspection disabled and field suggestions suppressed in production
- [ ] Debug/test endpoints removed or environment-gated

API lifecycle:

- [ ] Inventory of all endpoints and versions; old versions deprecated with `Deprecation`/`Sunset` headers, removed after sunset with 410
- [ ] Security patches applied to all active versions; regular audits for shadow endpoints
- [ ] Staging/sandbox never share production data

Business logic:

- [ ] CAPTCHA or proof-of-work on sensitive flows; per-user limits on coupon redemption, account creation, similar operations
- [ ] Velocity checks on financial transactions (amounts, frequencies, patterns); device fingerprinting/behavioural analysis for high-value operations
- [ ] Webhook URL validation against SSRF via callback registration

## Detail Files

- `~/workspace/custom-skills/security-audit-php/references/api-security-code-authorization.md` — full PHP vulnerable/secure examples for API1 (BOLA: scoped query, Symfony voter, Laravel policy, scoped repository), API3 (mass assignment, DTO, serialization groups), API5 (role middleware). Open with `muse.read` when writing or reviewing those fixes.
- `~/workspace/custom-skills/security-audit-php/references/api-security-code-auth-abuse.md` — full PHP examples for API2 (API key placement, JWT, key generation), API4 (pagination clamp, rate-limit middleware, Symfony limiter), API6 (coupon redemption). Open with `muse.read` when writing or reviewing those fixes.
- `~/workspace/custom-skills/security-audit-php/references/api-security-code-config.md` — full PHP examples for API7 (webhook/avatar SSRF), API8 (CORS, error handling, methods, headers), API9 (version deprecation middleware, debug gating), API10 (validated payment consumption). Open with `muse.read` when writing or reviewing those fixes.
- `~/workspace/custom-skills/security-audit-php/references/api-security-code-graphql-rest.md` — full PHP/GraphQL examples for introspection, depth/complexity, batching middleware, field-suggestion stripping, DataLoader N+1, and REST versioning middleware, Content-Type enforcement, HATEOAS links. Open with `muse.read` for GraphQL or REST-specific fixes.
- [modern-attacks.md](modern-attacks.md) — comprehensive SSRF coverage (cloud metadata, DNS rebinding, redirect bypasses, secure URL validation) behind API7.
- [security-headers.md](security-headers.md) — comprehensive security-header reference behind API8.
