<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication and Session Security Patterns

Weaknesses here are OWASP A07:2021 (Identification and Authentication Failures).
This file is the audit checklist: password hashing, sessions, JWT, MFA, rate
limiting, detection greps, SAML login CSRF, and reviewing fixes that change
which identity reads. Full class implementations and framework code live in the
detail files at the end.

## Password Hashing

Never store passwords with a fast hash — `md5()`, `sha1()`, `hash('sha256', $salt . $password)`,
or `crypt()` with a weak algorithm (`$1$` is MD5-based). Fast hashes are trivially
crackable with rainbow tables and GPUs, salt or not. Always use
`password_hash()` / `password_verify()`:

- **Argon2id preferred** (`PASSWORD_ARGON2ID`, PHP 7.3+ with libargon2): resistant
  to side-channel and GPU attacks. Defaults: `memory_cost` 65536 KiB (64 MiB),
  `time_cost` 4, `threads` 1.
- **bcrypt fallback** (`PASSWORD_BCRYPT`): `cost` 12, tuned to ~250 ms on the
  server. Silently truncates input past 72 bytes.
- `PASSWORD_DEFAULT` is currently bcrypt and may change in future PHP versions;
  use it to let PHP pick.

On every successful verify, check `password_needs_rehash($hash, $preferredAlgo, $preferredOptions)`
and, if true, rehash and persist — this upgrades stored hashes transparently when
the algorithm or cost parameters change. `password_verify` used anywhere with no
`password_needs_rehash` anywhere is a finding.

### Timing-Safe Comparison

Never compare hashes, tokens, or HMACs with `==`, `===`, or `strcmp()` — they leak
how many leading bytes match, and `strcmp()` adds type-juggling surprises. Use `hash_equals($known, $submitted)` (known string
first), e.g. `hash_equals(hash_hmac('sha256', $payload, $secretKey), $submittedSignature)`.

## Session Security

**Regenerate on authentication change.** Session fixation: an attacker plants a
session ID before login, then rides it after. Call `session_regenerate_id(true)`
after login (the `true` deletes the old session data) and after any other
authentication state change.

On login, store the user, an `authenticated` flag, IP, user agent, and
`last_activity`. On each request: require `authenticated === true`, log out if the
IP changed, log out after 1800 s (30 min) idle, then refresh `last_activity`.
Note the reference implementation stores the user agent but does not check it —
either check it or don't store it; a stored-but-unchecked field protects nothing.

Logout: clear `$_SESSION`, expire the cookie with the same path/domain/secure/
httponly/samesite it was set with, then `session_destroy()`.

Configuration (`php.ini`, or `ini_set()` before `session_start()`):

```ini
session.use_cookies = 1          ; cookies only, no URL session IDs
session.use_only_cookies = 1
session.use_trans_sid = 0
session.cookie_httponly = 1      ; no JavaScript access
session.cookie_secure = 1        ; HTTPS only
session.cookie_samesite = Lax    ; Strict is stronger, may break OAuth flows
session.sid_length = 48          ; minimum 32 recommended
session.sid_bits_per_character = 6
session.gc_maxlifetime = 1800    ; 30 minutes server-side
session.cookie_lifetime = 0      ; deleted when browser closes
session.use_strict_mode = 1      ; reject uninitialized session IDs
```

## JWT Best Practices

- Never decode the payload without verifying the signature.
- Never accept `"alg": "none"`, and never allow a mix such as
  `['HS256', 'RS256', 'none']` — algorithm confusion lets an attacker switch
  RS256 to HS256 and use the public key as the HMAC secret.
- Never take the algorithm from the token header; it is attacker-controlled.
  Pin it, bound to the key: `JWT::decode($token, new Key($publicKey, 'RS256'))`
  (firebase/php-jwt).
- Validate claims after decoding: `iss` and `aud` must equal the expected
  values, `exp` must be present and in the future (the library checks it, verify
  anyway), `nbf` if present must not be in the future.
- When issuing, set `iss`, `sub`, `aud`, `iat`, `nbf`, `exp` (3600 s TTL in the
  implementation), and `jti` = `bin2hex(random_bytes(16))` so tokens can be revoked.
  Merge custom claims first so the standard claims win.

## Multi-Factor Authentication (MFA/TOTP)

TOTP (RFC 6238) via a vetted library (`spomky-labs/otphp` or
`robthree/twofactorauth`), never hand-rolled.

- Enrollment: generate the secret with label = user email, issuer = application;
  hand out the provisioning URI as a QR code, don't expose the raw secret when a
  QR code is available. Store the secret encrypted, never log it.
- Store the secret as **pending** and activate MFA only after the user proves
  possession with a valid code.
- Verify with window 1 (±1 time step, 30 s) for clock drift.
- Backup codes (10 in the implementation): store hashed with `password_hash()`,
  show once, never again. The implementation generates 8-character hex codes
  (32 bits) — prefer longer, and rate-limit redemption either way.

## Rate Limiting and Account Lockout

Check limits **before** attempting authentication, by both IP and username
(lowercased): an IP limit stops one host brute-forcing many accounts, a username
limit stops a distributed attack on one account. Implementation values: 20
attempts per IP (15 min decay), 5 per user (30 min lockout); log every breach
and return the retry delay. Record failures against both counters with TTLs. On success,
clear the user counter but **not** the IP counter.

Layer progressive account lockout on top (implementation schedule, by failure count):
3 → 60 s, 5 → 300 s, 10 → 1800 s, 20 → 86400 s, persisted as
`failed_login_attempts` / `last_failed_login` / `locked_until`, reset on success.

## Frameworks (summary)

Full code in `authentication-frameworks.md`.

- **TYPO3**: authentication services chain by return code (≥200 authenticated,
  stop; ≥100 not authenticated, try next; >0 authenticated, continue; ≤0 failed,
  stop). Use `PasswordHashFactory` (Argon2id default since v9), `checkPassword()`,
  rehash when `isValidSaltedPW()` is false. Check `$GLOBALS['BE_USER']->isAdmin()`
  / `->check('tables_modify', $table)` before protected operations; sessions via
  `SessionManager` / `$GLOBALS['TSFE']->fe_user`. Login rate limit since v11
  (`BE`/`FE` `loginRateLimit`, default 5 attempts per 15 min).
- **Symfony**: `password_hashers: algorithm: auto` (Argon2id, bcrypt fallback),
  `login_throttling` 5 per 15 min, remember-me `secure`/`httponly`/`samesite: lax`,
  `access_control` by path and role. Custom authenticator returns a `Passport`
  (`UserBadge`, `PasswordCredentials`, `CsrfTokenBadge`, `RememberMeBadge`);
  voters decide VIEW/EDIT/DELETE by ownership, public flag, and admin role.
- **Laravel**: hashing driver `argon2id` (memory 65536, threads 1, time 4);
  `RateLimiter::for('login', …)` at 5/min keyed by IP + email, applied as
  `throttle:login`; gates/policies check ownership (`$user->id === $document->user_id`,
  delete also allows admin), enforced with `$this->authorize()`.

## Detection Patterns

```bash
# Insecure password hashing; verify without rehash support
grep -rn "md5(\$.*pass\|sha1(\$.*pass\|hash('md5'\|hash('sha1'\|hash('sha256'.*\$.*pass\|crypt(\$" --include="*.php" src/ Classes/
grep -rn "password_verify" --include="*.php" src/ Classes/
grep -rn "password_needs_rehash" --include="*.php" src/ Classes/

# Session regeneration present? Insecure session config?
grep -rn "session_start\|session_regenerate_id" --include="*.php" src/ Classes/
grep -rn "session.cookie_httponly.*0\|session.cookie_httponly.*Off\|session.cookie_secure.*0\|session.cookie_secure.*Off\|session.use_only_cookies.*0\|session.use_trans_sid.*1" --include="*.ini" .

# Timing-unsafe comparison vs hash_equals
grep -rn "===.*\$.*token\|===.*\$.*hash\|===.*\$.*hmac\|strcmp.*token\|strcmp.*hash" --include="*.php" src/ Classes/
grep -rn "hash_equals" --include="*.php" src/ Classes/

# JWT: algorithm pinning, none, mixed algorithms
grep -rn "JWT::decode\|new Key(" --include="*.php" src/ Classes/
grep -rn "'none'" --include="*.php" src/ Classes/ | grep -i jwt
grep -rn "alg.*HS256.*RS256\|alg.*none" --include="*.php" src/ Classes/

# MFA implemented at all?
grep -rni "totp\|two.factor\|2fa\|mfa\|otp" --include="*.php" src/ Classes/
grep -rn "OTPHP\|TwoFactor\|GoogleAuthenticator" --include="*.php" src/ Classes/
```

### SAML Login CSRF (Unsolicited Responses)

```bash
# ACS validation: a call without a request ID accepts any signed response
grep -rn "processResponse(\|->isValid(" --include="*.php" src/ Classes/
# Is the AuthnRequest ID kept per browser? (login() with $stay = true returns the URL)
grep -rn "getLastRequestID\|->login(" --include="*.php" src/ Classes/
grep -rn "rejectUnsolicitedResponsesWithInResponseTo" --include="*.php" src/ Classes/ config/ Configuration/
```

**Finding:** the Assertion Consumer Service calls php-saml `processResponse()` or `Response::isValid()` with no request ID, so any response validly signed by the IdP logs the browser in. An attacker with their own IdP account posts their response from the victim's browser, and the victim works in the attacker's account (login CSRF, CWE-352). Assertion-replay protection does not prevent this; each response is fresh.

**Expected:** after `login()` with `$stay = true` the SP stores `Auth::getLastRequestID()` for this browser and passes it to `processResponse($id)` / `isValid($id)`, which then also rejects a response without `InResponseTo`. `strict` is `true`: without strict mode php-saml skips the `InResponseTo` comparison even when it receives the request ID. `security.rejectUnsolicitedResponsesWithInResponseTo` is on; it only rejects a response with `InResponseTo` when no ID was passed, so it binds nothing alone. IdP-initiated login (no `InResponseTo`) is an explicit opt-in, and the opt-in is no mitigation: no request ID binds an unsolicited response to the browser, so login CSRF stays open for every settings record that enables it. Report enabled IdP-initiated login as a finding unless the owner accepted that risk in writing. The IdP's POST to the ACS is cross-site, so a session cookie with `SameSite=Lax` (TYPO3 FE default; BE is `Strict`) is not sent with it: the ID needs its own cookie with `SameSite=None; Secure; HttpOnly`, HMAC-signed and valid for minutes. Over HTTPS the cookie name carries the `__Host-` prefix: a signed value is not bound to the browser, so an attacker who can set cookies for the host (a sibling subdomain with `Domain=`, or plain HTTP without HSTS) could otherwise plant the cookie of their own login. Where IdP-initiated login is switched on and the IdP signs only the assertion, the outer `InResponseTo` can be deleted, and php-saml then skips the `SubjectConfirmationData/@InResponseTo` comparison: read that attribute too and treat it like an outer one. Reference fix: [lufox-digital/t3x-nr-saml-auth#136](https://github.com/lufox-digital/t3x-nr-saml-auth/pull/136).

## Remediation Priority

| Severity | Finding | Timeline |
|----------|---------|----------|
| Critical | MD5/SHA1 password hashing | Immediate |
| Critical | Missing session regeneration after login | Immediate |
| Critical | JWT algorithm confusion vulnerability | Immediate |
| High | No rate limiting on authentication endpoints | 24 hours |
| High | Missing account lockout | 24 hours |
| High | Timing-unsafe token comparison | 48 hours |
| Medium | No password rehashing on algorithm upgrade | 1 week |
| Medium | Insecure session cookie configuration | 1 week |
| Medium | Missing MFA support | 2 weeks |
| Low | No idle session timeout | 2 weeks |

## Fixes That Change Which Identity Reads

A frequent fix for broken access control moves a read from a privileged service account to the signed-in user's own credentials, so that the directory or database enforces what the user may see. The fix closes the leak and opens two new sets of behaviour. A review of such a fix covers both, besides the question whether any data still leaks.

**The new failure outcomes.** The read can now fail for reasons the service account never hit. Give each one its own response:

| Outcome of the read under the user's credentials | Response |
|---|---|
| The backend rejects the credentials (password changed or expired, account locked) | End the session; an API answers 401, a browser page redirects to the login page |
| The backend accepts the credentials but denies this read (LDAP `insufficientAccessRights`, or `noSuchObject` where the access rules hide the entry; SQL `permission denied`) | Answer 403 or show the object as not visible; keep the session |
| The backend is unreachable or times out | Answer 503 and keep the session; the next request can succeed |
| The read succeeds with an empty result (a denied search can also arrive this way) | Render the empty state; do not treat it as a failure |

Tell the outcomes apart by the backend's error code, not by the fact that the read failed. A handler that maps the first and third outcome to one response either logs users out during an outage or keeps a dead session alive; one that ends the session on a denied read logs users out whenever they open something they may not see. A handler that treats an empty result as an error shows an error page instead of the empty state.

Reading as the user on every request usually means the application keeps the user's password server-side, for example in the session store. That is a new copy of a secret: review where it is stored, who can read it, and when it is deleted.

**Every copy of the result.** List each place the old read's result was kept: an in-process cache, a per-user snapshot, a rendered-page cache, an ETag. For each copy, check four things:

- Its key cannot be produced by another user. Take the identity part of the key from the authenticated session, never from request data. Encode the other parts without ambiguity, for example as a length-prefixed or JSON-encoded list of every (name, value) pair in request order. Sort the pairs only where the endpoint's result does not depend on their order; reordered requests then share a key.
- A write by the user updates the copy the next request reads, not only the copy of the current request.
- A write applied to a stale copy stays correct: adding a member who is already present, or removing one who is already gone, is a no-op.
- Entries the service account wrote before the fix deployed cannot be served afterwards: flush the store on deploy, or change the key format so old entries never match.

Logout, the session end in the first table row, and a password change made through the application clear the copies keyed to that user. A change made outside the application, directly in the directory, reaches the copies only when they expire: state their lifetime in the release notes.

## Detail Files

- `~/workspace/custom-skills/security-audit-php/references/authentication-implementations.md` — full PHP classes: password
  verify/rehash, session login/logout/validate, session ini + programmatic
  config, JWT validator/issuer, TOTP and MFA enrollment, rate limiter, account
  lockout, and PHPUnit tests for hashing, sessions, and rate limiting. Open with
  `muse.read` when writing or reviewing the actual code.
- `~/workspace/custom-skills/security-audit-php/references/authentication-frameworks.md` — TYPO3, Symfony, and Laravel
  authentication/authorization code (auth services, security.yaml, authenticator
  and voter, hashing/rate-limit/gate/policy). Open with `muse.read` when the
  audited codebase uses one of these frameworks.

Related: `owasp-top10.md` (A07:2021), `api-key-encryption.md` (key storage),
`security-logging.md` (logging authentication events),
https://www.php.net/manual/en/function.password-hash.php,
https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html,
https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
