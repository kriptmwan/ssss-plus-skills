<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attack Patterns

Audit rules for SSRF, mass assignment, race conditions, JSON prototype
pollution, and CodeQL `js/xss-through-dom` in PHP apps. Full vulnerable/secure
code for each topic lives in the detail files at the end; this file keeps the
checks, payloads, and detection patterns.

## SSRF

SSRF induces the server to request an attacker-chosen domain. In cloud
environments it reaches instance metadata, internal APIs, and private network
resources. Flag any fetch of a user-supplied URL: `file_get_contents($url)`,
cURL with dynamic `CURLOPT_URL`, `fopen`/`readfile`/`copy`/`get_headers` on
dynamic input, `SoapClient` with user-controlled WSDL, `simplexml_load_file`
on a remote path, `gethostbyname` on user input.

### Cloud metadata targets

- AWS IMDSv1: `http://169.254.169.254/latest/meta-data/iam/security-credentials/`
- GCP: `http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`
- Azure: `http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01`
- DigitalOcean: `http://169.254.169.254/metadata/v1/`

IMDSv2 is not a fix if the SSRF controls method and headers: `PUT
http://169.254.169.254/latest/api/token` with
`X-aws-ec2-metadata-token-ttl-seconds: 21600`, then GET metadata with
`X-aws-ec2-metadata-token: <token>`. Check for attacker control of cURL
`CURLOPT_CUSTOMREQUEST`/`CURLOPT_HTTPHEADER`.

### Validation bypasses to test

Blocklist host checks (`localhost`, `127.0.0.1`, `::1`, `169.254.169.254`)
fail against: decimal IP `2130706433`, octal `0177.0.0.1`, hex `0x7f000001`,
`[::1]`, IPv6-mapped `[::ffff:127.0.0.1]`, URL-encoded host
`%31%32%37%2e%30%2e%30%2e%31`, open redirect to the metadata IP, attacker DNS
resolving to `127.0.0.1`, `expected.com@attacker.com` (auth confusion), and
null bytes `expected.com%00.attacker.com`.

DNS rebinding is a TOCTOU: validation resolves a public IP, then the request
re-resolves after the attacker's short TTL expires and hits an internal IP.
Fix by pinning the validated IP into the connection (`CURLOPT_RESOLVE` with
`host:80:ip` and `host:443:ip`), disabling redirects
(`CURLOPT_FOLLOWLOCATION, false`), and setting a timeout (10s in examples).

### Safe fetching

Allowlist, never blocklist: `https` scheme only, explicit allowed hosts,
reject URL credentials (`user:pass@host`), resolve DNS and reject
private/reserved IPs (`FILTER_VALIDATE_IP` with
`FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE`), HTTPS-only cURL
protocols for the request and any redirect, `CURLOPT_SSL_VERIFYPEER` on and
`CURLOPT_SSL_VERIFYHOST = 2`, no redirects by default, 10s timeout.

Two gaps to check in code that looks like the example `SafeUrlFetcher`: it
validates the resolved IP but lets cURL re-resolve, so rebinding still applies
unless the IP is pinned with `CURLOPT_RESOLVE`; and `gethostbyname` is
IPv4-only, so IPv6 hosts escape the internal-IP check.

Framework patterns: Symfony `NoPrivateNetworkHttpClient` wraps `HttpClient`
and throws `TransportException` when the resolved IP is private. Laravel
(`Http::timeout(10)->withOptions(['allow_redirects' => false])`) and TYPO3
(`RequestFactory` with `timeout`/`allow_redirects => false`) have no such
guard — validate scheme and host against an allowlist before the call. An
allowlist alone does not stop DNS rebinding if an allowed host can resolve to
a private address; that needs resolved-IP checking or pinning as above.

## Mass Assignment

Binding user input directly to object properties or DB fields lets an attacker
set fields they should not reach: `is_admin`, `role`, `price`. Vulnerable
shapes: a `property_exists` loop assigning every request key, and
`array_merge($defaults, $_POST)` letting POST override `role`/`isAdmin`. Fix:
iterate an explicit allowlist (`name`, `email`) and assign only those.

- **Laravel:** `protected $guarded = []` makes everything fillable — flag it.
  Prefer `$fillable` (allowlist) over `$guarded` (blocklist, less safe).
  Passing only `$request->validate([...])` output to `User::create()` removes
  the risk; `->fill($request->all())` reintroduces it.
- **Symfony:** the form type defines accepted fields; fields not added
  (`role`, `isAdmin`) cannot be submitted. Check `handleRequest`/`isValid`
  before persist/flush.
- **TYPO3 Extbase:** `__trustedProperties` is an HMAC-signed list of allowed
  form field names. `allowAllProperties()` disables the protection — flag it.
  Where dynamic mapping is needed, `allowProperties('name', 'email')` plus
  `skipProperties('role', 'isAdmin', 'deleted')` in the `initialize*Action`.

Detection: `protected $guarded = []`, `->allowAllProperties()`,
`array_merge` with `$_POST`/`$_REQUEST`, `foreach` over `$_POST` with
`property_exists`, `extract($...)`, `->fill($request->all())`,
`fromArray($_...)`.

### TYPO3: the HMAC does not sign the `__identity` value (IDOR)

`__trustedProperties` signs the *names* of the form fields, not their values.
A form bound to a persisted object renders a hidden
`tx_<plugin>[booking][__identity]` field holding its uid; the property mapper
loads whatever object that uid names and applies the allowed properties to it.
Changing the value in the browser passes the HMAC check untouched, so trusted
properties decide *which* fields may change, never *whose* object changes.

Ownership must be checked in the write action, against the logged-in user,
and the refusal must be returned — since TYPO3 v12 a `redirect()` that is not
returned does not stop the action:

```php
$userId = (int)$this->context->getPropertyFromAspect('frontend.user', 'id');
if ($userId === 0 || $booking->getCustomerUid() !== $userId) {
    return $this->redirect('list');
}
$this->bookingRepository->update($booking);
```

A check in the *edit* action, which renders the form only for the owner, does
not protect the *update* action: the attacker submits their own validly signed
form with a different uid. Audit method: list every
`update*Action`/`delete*Action`/`save*Action` that writes a mapped object and
check each for an ownership check on that object.

## Race Conditions

Timing-dependent behaviour yields duplicate transactions, inventory
overselling, privilege escalation, and file corruption. The core shape is
TOCTOU: check, then act on a value another request may have changed.

- **Money/inventory:** replace read-check-write with one atomic statement —
  `UPDATE wallets SET balance = balance - :amount WHERE user_id = :userId
  AND balance >= :amount`, then require `rowCount() > 0`. Or pessimistic
  locking: `SELECT ... FOR UPDATE` inside a transaction. Or optimistic
  locking: a `version` column, `UPDATE ... WHERE id = ? AND version = ?`,
  retry on `rowCount() === 0` (examples cap at 3 attempts with 1–10ms random
  sleep).
- **Doctrine:** `#[ORM\Version]` enables optimistic locking;
  `$em->find(Product::class, $id, LockMode::PESSIMISTIC_WRITE)` is
  `SELECT ... FOR UPDATE`. Wrap in begin/flush/commit with rollback on throw.
  A bare find-modify-flush is the vulnerable shape.
- **Files:** `file_exists` then `file_put_contents` is TOCTOU. Use
  `fopen($path, 'x')` (`O_EXCL`, atomic create-or-fail), or hold `flock(...,
  LOCK_EX)` across read-transform-truncate-write-`fflush`.
- **Mutexes:** a file mutex (`/tmp/mutex_<md5(name)>.lock`, `LOCK_EX|LOCK_NB`
  polled every 50ms to a deadline, 10s default) suits single-server deploys.
  Multi-server needs a distributed lock: Redis `SET lock:<resource> <token>
  NX PX <ttl>` (random token, 5000ms default TTL) released only by a Lua
  compare-and-delete so only the holder can release. That example is a
  simplified single-instance lock, not full Redlock.

Detection: `file_exists` guarding `file_put_contents`, `SELECT` without
`FOR UPDATE` in a write flow, read-then-write pairs (`getBalance`/
`updateBalance`), Doctrine find-`set`-`flush`, dynamic `unlink`/`rename`/
`mkdir`.

## Prototype Pollution via JSON

Prototype pollution is a JavaScript vulnerability; PHP is the vector when an
API stores or forwards JSON to a JS frontend or Node service, or embeds it in
a `<script>` tag, without removing `__proto__`, `constructor`, and
`prototype` keys. PHP itself is unaffected.

Strongest defence is schema validation: save only expected keys with expected
types (Laravel `validate()` output, a Symfony Serializer DTO where only
declared properties map). Where arbitrary JSON must pass through, recursively
strip the three dangerous keys, cap nesting depth (10) and payload size
(1 MiB), decode with `JSON_THROW_ON_ERROR`, and require an array root.

Detection: `json_decode(..., true)` on superglobals or raw request body
without validation, echoing `json_encode($data)` to the frontend,
`JsonResponse($data)` / `response()->json($request...)` forwarding raw input,
JSON embedded in `<script>` tags.

## CodeQL `js/xss-through-dom`

The query tracks taint from DOM sources (`element.getAttribute()`,
`document.querySelector().dataset`) to sinks (`script.src`,
`element.innerHTML`). A boolean validation function does **not** break the
taint chain: after `if (!isSafeUrl(cfgPath)) return;`, `script.src = cfgPath`
still alerts, because the original tainted value reaches the sink.

Fix by returning a new constructed value, not the input:

```javascript
function sanitizeScriptUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    if (parsed.origin !== window.location.origin) return null;
    return parsed.href;  // new string, taint chain broken
  } catch {
    return null;
  }
}
```

Common fixes: `data-src` → `script.src` and `data-url` → `window.location`
take `new URL(...).href` with an origin check; `el.dataset.template` →
`innerHTML` takes `textContent` or DOMPurify; `data-path` → `fetch(...)`
takes `new URL(...).pathname` with an allowlist. Detection: `getAttribute` or
`dataset` values flowing into `.src =`, `.href =`, or `innerHTML =`.

## Remediation Priority

| Vulnerability | Severity | CVSS | Action | Timeline |
|--------------|----------|------|--------|----------|
| SSRF to cloud metadata | Critical | 9.0–9.8 | URL allowlist, block metadata IPs | Immediate |
| Mass assignment (admin fields) | High | 7.0–8.5 | Fillable/allowlist, audit form handlers | 24 hours |
| Race condition (financial) | High | 7.0–8.0 | DB locking, atomic operations | 24 hours |
| SSRF to internal services | High | 7.0–8.5 | Block private ranges, `NoPrivateNetworkHttpClient` | 48 hours |
| DOM XSS via data attributes | Medium | 4.0–6.5 | Return new sanitized values, not booleans | 1 week |
| Race condition (non-financial) | Medium | 4.0–6.5 | File locking, optimistic concurrency | 1 week |
| JSON prototype pollution | Medium | 4.0–6.0 | Sanitize keys, DTOs/validation | 1 week |
| Mass assignment (non-critical) | Low | 2.0–4.0 | Explicit allowlists | 2 weeks |

## Detail Files

Full vulnerable/secure code examples. Open with `muse.read` only when
implementing or reviewing that topic:

- `references/modern-attacks-ssrf-code.md` — metadata/IMDSv2 chains, DNS
  rebinding and IP pinning, bypass list, `SafeUrlFetcher`, Symfony/Laravel/
  TYPO3 fetch patterns.
- `references/modern-attacks-mass-assignment-code.md` — hydration and
  `array_merge` examples, Laravel fillable/guarded, Symfony forms, TYPO3
  trusted properties and the `__identity` controller.
- `references/modern-attacks-race-code.md` — atomic wallet update, `SELECT
  FOR UPDATE`, optimistic locking, Doctrine locking, `O_EXCL`/`flock`, file
  mutex, Redis lock.
- `references/modern-attacks-json-dom-code.md` — JSON sanitizer and
  `SecureJsonDecoder`, Symfony DTO and Laravel validation, CodeQL boolean vs
  sanitized-return examples and scenario table.
