<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Frontend / Client-Side Security Reference

Client-side JavaScript runs in an untrusted environment: attackers can
manipulate the DOM, intercept messages, and abuse browser APIs. This reference
covers the critical frontend vulnerability classes, their detection patterns,
and the fixes. Vulnerable/secure code pairs and full server/CI configurations
live in the detail files listed at the end.

Standards: OWASP A03:2021 (Injection), A04:2021 (Insecure Design), A05:2021
(Security Misconfiguration), A07:2021 (Identification and Authentication
Failures); CWE-79 (XSS), CWE-346 (Origin Validation Error), CWE-598 (GET with
Sensitive Query Strings), CWE-922 (Insecure Storage of Sensitive Information).

---

## 1. DOM-Based XSS

DOM-based XSS happens entirely in the browser: untrusted data from a
**source** reaches a dangerous **sink** without sanitization, and the payload
never reaches the server.

**Sinks** (parse HTML or execute code): `element.innerHTML`,
`element.outerHTML`, `element.insertAdjacentHTML()`, `document.write()` /
`document.writeln()`, `eval()`, `Function(string)`, `setTimeout(string, ms)`
and `setInterval(string, ms)` (string form calls `eval` internally),
`jQuery.html()` (delegates to `innerHTML`), `jQuery.append()` /
`jQuery.prepend()` (parse HTML strings). Also `location.href = ...` and
`location.assign()`, which can navigate to `javascript:` URLs.

**Sources** (attacker-controlled): `location.hash`, `location.search`,
`location.href` / `document.URL`, `window.name` (set by the opener, persists
across navigations), `postMessage` data (any origin, unless validated).
Partially controlled: `document.referrer` (attacker controls the referring
page), `document.cookie` (injectable via subdomain or XSS). Web Storage is a
source once a prior XSS has compromised it.

**Tracing:** find every read of `location.*`, `document.referrer`,
`window.name`, and `message` handlers; follow each value through assignments,
parameters, and returns; check sanitization at each step (encoding must match
the context — HTML entities for HTML sinks, JS escaping for JS sinks); flag
where it reaches a sink; confirm with a proof-of-concept URL or message.

**Fix:** `textContent` / `setAttribute` and DOM construction
(`createElement` + `textContent`) instead of HTML sinks; function references,
never strings, to `setTimeout`/`setInterval`; jQuery `.text()` instead of
`.html()`; DOMPurify before any unavoidable HTML rendering; CSP with
`script-src` restrictions and nonces, without `'unsafe-eval'`; ESLint
`no-eval`, `no-new-func`, `no-implied-eval`. Audit jQuery `.html()`,
`.append()`, `.prepend()`, and `.after()`.

A URL that passed a scheme allowlist is still not safe interpolated into a
quoted HTML attribute. The WHATWG parser keeps `"`, `'` and backtick
unescaped in the host: `new URL('https://x"onmouseover=alert(1)//').href`
returns the quote unchanged (Node 26.13, Chromium 143), so
`` `<a href="${url.href}">` `` breaks out of the attribute and adds a handler.
Set the property (`link.href = url.href`) instead of building markup, or
attribute-escape `& " ' < >`.

**Detection** (`grep -rnP`, PCRE, so `\s` behaves; POSIX-ERE grep needs
`[[:space:]]` instead):

```bash
INC='--include=*.js --include=*.ts --include=*.jsx --include=*.tsx'
grep -rnP '\.(innerHTML|outerHTML)\s*=' $INC .
grep -rnP 'document\.write(ln)?\s*\(' $INC .
grep -rnP '\beval\s*\(|new\s+Function\s*\(' $INC .
grep -rnP 'set(Timeout|Interval)\s*\(\s*['\''"`]' $INC .
grep -rnP '\.insertAdjacentHTML\s*\(' $INC .
grep -rnP '\$\(.*\)\.(html|append|prepend|after)\s*\(' --include='*.js' --include='*.ts' .
```

## 2. Subresource Integrity (SRI)

SRI lets the browser verify a fetched script or stylesheet has not been
tampered with; without it, a compromised CDN injects code into every site
loading from it. Use it **always** for third-party CDN resources,
**recommended** for any domain you do not fully control, **optional**
same-origin. Default algorithm `sha384` (`sha256`, `sha512` also supported);
generate with `openssl dgst -sha384 -binary | openssl base64 -A` or
`npx ssri`. Cross-origin SRI requires `crossorigin="anonymous"` — without it
the integrity check cannot pass and the resource is blocked. Automate hash generation in
the build pipeline and monitor CSP reports for mismatches.

Detection: external `<script src="https://...">` / `<link href="https://...">`
tags with no `integrity` attribute:

```
<script[^>]+src=["']https?://[^"']+["'][^>]*>  (without 'integrity' in the tag)
<link[^>]+href=["']https?://[^"']+["'][^>]*>   (without 'integrity' in the tag)
```

## 3. postMessage Security

Two failure classes: **receiving** untrusted messages (missing origin
validation — any window can iframe the page and send a payload) and
**sending** to untrusted origins (wildcard `targetOrigin` — if the child
frame navigates away, the secret goes to whoever occupies it). `postMessage`
uses structured clone, so a sender can deliver unexpected types (`Blob`,
`ArrayBuffer`, `File`, `MessagePort`, nested objects); handlers must validate
type and shape, not assume a string, and never evaluate or HTML-render the
value unchecked.

**Fix:** strict `event.origin` allowlist in every `message` handler;
validate `event.data` type/shape before processing; safe sinks
(`textContent`); explicit `targetOrigin`, never `'*'` for sensitive data;
`MessageChannel` for trusted bidirectional communication.

```
addEventListener\s*\(\s*['"]message['"]   (then check for event.origin validation)
\.postMessage\s*\([^)]*,\s*['"]\*['"]   (wildcard targetOrigin)
```

## 4. Client-Side Storage Security

`localStorage` and `sessionStorage` are readable by any JavaScript on the
origin; one XSS grants full read/write to everything stored. Never store:
authentication tokens (JWT, API keys) or session IDs (no `httpOnly`
protection; stolen via XSS, session hijacking), passwords/secrets, CSRF
tokens, PII (email, SSN, phone — in `localStorage` it persists after the
tab closes), or financial data (PCI-DSS). Non-sensitive preferences (theme,
language, sidebar state) are fine.

**Fix:** server-set `httpOnly; Secure; SameSite=Strict` cookies for
authentication, sent via `fetch(..., { credentials: 'include' })`; sensitive
state server-side behind the session cookie; audit every `setItem` call;
clear both storages on logout.

```
localStorage\.setItem\s*\(\s*['"][^'"]*(?:token|secret|password|key|session|jwt|auth|ssn|credit)[^'"]*['"]
sessionStorage\.setItem\s*\(\s*['"][^'"]*(?:token|secret|password|key|session|jwt|auth|ssn|credit)[^'"]*['"]
```

## 5. CORS Misconfiguration

CORS relaxes the Same-Origin Policy; misconfiguration lets an attacker read
authenticated responses from a victim's browser.

- **Origin reflection** — echoing the request `Origin` verbatim in
  `Access-Control-Allow-Origin` allows every origin; combined with
  `Access-Control-Allow-Credentials: true` it is the most common exploitable
  CORS flaw.
- **Wildcard with credentials** — `Allow-Origin: *` plus
  `Allow-Credentials: true` is forbidden by the spec and browsers block it,
  but custom middleware may not enforce this.
- **Null origin** — never whitelist `null`; an attacker triggers it with a
  sandboxed iframe or a `data:` URL and reads the credentialed response.

**Fix:** validate `Origin` against an explicit allowlist; always send
`Vary: Origin` when CORS headers are dynamic (prevents cache poisoning);
limit allowed methods/headers to what is needed; set
`Access-Control-Max-Age` to cut preflight volume; reject preflights from
unknown origins. Full PHP/nginx/Apache configurations, vulnerable and secure,
are in the server-and-CI detail file.

```
Access-Control-Allow-Origin.*(\$_SERVER\['HTTP_ORIGIN'\]|\$http_origin|\$.*origin)  (reflection)
Access-Control-Allow-Origin.*\*  +  Access-Control-Allow-Credentials.*true
Access-Control-Allow-Origin.*null
```

## 6. JavaScript Dependency Security

A compromised third-party package can exfiltrate data from every application
that installs it. Run `npm audit` / `yarn audit` / `pnpm audit` in CI and
fail the build on high/critical findings (`--audit-level=high`); consider
Snyk or Socket.dev (typosquatting, install scripts, obfuscated code) and
Renovate/Dependabot for update PRs.

Lock files (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) pin exact
versions and integrity hashes: commit them, review their diffs in PRs, and
install lock-file-strict in CI — `npm ci`, `yarn install --frozen-lockfile`
(v1), `yarn install --immutable` (v2+) — never plain `npm install` /
`yarn install`, which can resolve unexpected versions. Set
`ignore-scripts=true` in `.npmrc` to block install-time code execution from
untrusted packages. Audit commands, tool table, and GitHub Actions / GitLab
CI examples are in the server-and-CI detail file.

Detection: missing lock file; `.npmrc` without `ignore-scripts=true`; CI
running `npm install` (other than `--package-lock-only`) or `yarn install`
without `--frozen-lockfile`/`--immutable`.

## 7. Dynamic Code Execution

Any API converting a string to code is an injection point (the §1 sinks:
`eval`, `new Function`, string timers, `document.write`). Template construction through
`eval`/`new Function` re-parses attacker text as code, so
`${constructor.constructor("alert(1)")()}` executes in page context.

**Fix:** avoid entirely. Use a restricted expression parser (e.g. mathjs
with its functions/constants restricted — `evaluate` is not a sandbox by
itself), an operation allowlist instead of dynamic dispatch, and function
references for timers. Detection: the §1 patterns, plus a variable (possibly
a string) as first timer argument: `setTimeout\s*\(\s*[^()\s,]+\s*,`.

## 8. Client-Side Open Redirects

A trusted domain redirecting to an attacker site enables phishing and OAuth
token theft. Sinks: `location.href =`, `location.assign()`,
`location.replace()`, `window.open()` fed from URL parameters — including
`javascript:` targets — and server-rendered `<meta http-equiv="refresh">`
with user input.

String checks fail: `url.startsWith('/')` admits `//evil.com`
(protocol-relative); `url.includes('example.com')` admits
`https://evil.com/example.com` and `https://example.com.evil.com`. Parse with
`new URL(userUrl, location.origin)`, require scheme `http:`/`https:`, check
`parsed.origin` against an allowlist (or equality with the page origin for
same-site redirects), fall back to `'/'`, and return the parsed `href` —
never `pathname + search + hash`, because the browser re-parses the returned
string and `/.//evil.com` has the path `//evil.com`. Note
`blob:https://app.example.com/<id>` carries the page's own origin, so the
scheme check is not optional. Log and alert on blocked attempts.

The parser rewrites input before an origin exists: it removes tab, LF and CR
anywhere in the URL, treats `\` like `/` in http(s) URLs, and resolves dot
segments, so a string-level check is evaluated against one URL while the
browser navigates to another. If a string sanitizer cannot be avoided, strip
control characters and backslashes first, collapse slash runs second, then
parse and assert the same origin. Keep this payload table as regression tests
next to the sanitizer, asserting the scheme and origin of the returned value
re-parsed against the page URL (an origin-only assertion passes the `blob:`
row). Both secure functions in the examples detail file return a same-origin
http(s) URL for every row (measured with Node 26.13 and Chromium 143; the
`blob:` row with Node 26.13 only):

| Payload | What it exercises |
|---|---|
| `javascript:alert(1)`, `data:text/html,...` | scheme allowlist |
| `blob:https://app.example.com/<id>` | non-HTTP scheme that carries the page's origin |
| `//evil.example`, `https://evil.example` | protocol-relative and absolute URLs |
| `/\evil.example`, `\\evil.example` | backslash read as slash |
| a raw tab, LF or CR between the slashes (`/<TAB>/evil.example`; a query parameter carries it as `%09`, `%0A`, `%0D` and hands it on decoded) | control characters the parser removes |
| `/.//evil.example`, `/%2e//evil.example` | dot segments that leave a path starting with `//` |
| `https://app.example.com@evil.example` | userinfo before the real host |

```
location\.(href\s*=|assign\s*\(|replace\s*\().*(?:URLSearchParams|location\.search|location\.hash|getParameter)
window\.open\s*\(.*(?:URLSearchParams|location\.search|location\.hash)
```

## 9. Password Forms Submitted as GET

A `<form>` without `method` uses `method="get"`: a native submit navigates to
the `action` URL (the current URL when `action` is absent) with every named
field in the query string. A password form relying on a JavaScript submit
handler is still submitted natively when JavaScript is disabled, blocked, or
fails to load, and when the user presses Enter before the handler is
registered (slow network, large bundle, pre-hydration). The passwords land in
browser history, in the access logs of every reverse proxy and web server on
the path, and, under the default referrer policy, in the `Referer` header of
same-origin requests from the next page (CWE-598, OWASP A04:2021).

Real case: netresearch/ldap-selfservice-password-changer had no `method` on
its change-, reset- and forgot-password forms. With JavaScript off, Enter on
the change page navigated to
`/?username=…&current_password=…&new_password=…&confirm_password=…` and on
the reset page to `/reset-password?new_password=…&confirm_password=…`; the
forgot-password form has no password field, so a native submit puts the
username or e-mail in the URL. Fixed in
[lufox-digital/ldap-selfservice-password-changer#741](https://github.com/lufox-digital/ldap-selfservice-password-changer/pull/741).

**Fix:** every form containing a password field declares `method="post"`.
That alone is complete only when the `action` endpoint accepts a form-encoded
POST and handles it. When the endpoint accepts only JSON from the script, a
native POST goes to the page URL, fails or is ignored, and the user sees no
result — so also render the submit button `disabled` (with
`autocomplete="off"`, or Firefox restores the enabled state on reload),
enable it in the same code that registers the handler, show a `<noscript>`
notice, and serve the script under a versioned URL so a cached older script
cannot run against a newer template shipping the disabled button. Check every
submit button for `formmethod` (and `formaction`): `formmethod="get"`
overrides the form's `method="post"`, an invalid value such as
`formmethod="pot"` means GET, and Enter in a field submits only through the
first button — test each button.

**Detection:** in server-side templates (`.html`, `.htm`, `.twig`, `.tmpl`,
`.gohtml`, `.tpl`, `.php`, `.erb`, `.hbs`, `.j2`, `.jinja`, `.njk`,
`.cshtml`), find a `<form>` tag without `method="post"` whose body mentions
`password`. Match the whole file as one record: the tag and its attributes
often span lines, and the input is often rendered by a partial or component —
in the real case the page template held
`{{ template "input" InputOpts "current_password" … "password" … }}` and the
partial rendered `type="{{ .Type }}"`, so `type="password"` existed in no
source file.

```bash
# GNU grep: -z reads each file as one record, so the pattern spans lines
grep -rlzPi --include='*.html' --include='*.htm' --include='*.twig' \
  --include='*.tmpl' --include='*.gohtml' --include='*.tpl' --include='*.php' \
  --include='*.erb' --include='*.hbs' --include='*.j2' --include='*.jinja' \
  --include='*.njk' --include='*.cshtml' \
  --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=vendor \
  '<form\b(?!(?:<[?%][\s\S]*?[?%]>|[^>])*?\smethod\s*=\s*["\x27]?post(?![\w-]))(?:<[?%][\s\S]*?[?%]>|[^>])*>(?:(?!</form)[\s\S])*?password' .
```

The pattern is a regex over template source, not an HTML parser: a `>` inside
a quoted attribute value, `</form` inside an HTML comment, or server code
inside the tag can make it miss a form or report a correct one — confirm each
hit, and check the rendered HTML where the template is unusual. It also
reports forms whose label or help text mentions "password" (a
forgot-password form, which still leaks the username or e-mail), reports
`method="{{ m }}"` and `method="dialog"` (confirm the rendered value), and
misses framework-rendered tags (TYPO3 Fluid `<f:form>`, Symfony
`form_start()`). Component markup (JSX, Vue, Svelte) is excluded, but such a
form can exist before its handler is registered (rendered first, bound after
an await or in a later effect) and a server-rendered one (Next.js, Nuxt,
SvelteKit) can be submitted before hydration — check those in the rendered
HTML and in the order the script creates the form and registers the handler.

**Verification:** (1) With JavaScript disabled (browser settings, or Chromium
`--blink-settings=scriptEnabled=false`), fill the form with synthetic values
and press Enter in the last field. (2) Read the address bar and the server or
proxy access log: a finding shows field names and values in the query string;
after the fix, no navigation happens (button disabled) or a POST is sent, and
the address bar may show the `action` URL but never field values. (3) With
JavaScript enabled, throttle the network, reload, and press Enter before the
script loads — same result as (2). (4) In Firefox, reload with scripts
blocked and check the submit button is still disabled.

## Detail Files

- `references/frontend-security-examples.md` — vulnerable/secure code pairs
  for §1–§4 and §7–§9 (DOM XSS, SRI hash generation and tags, postMessage,
  storage, dynamic execution, redirect validators, password-form markup).
  Open with `muse.read` when writing up a finding or a fix.
- `references/frontend-security-server-and-ci.md` — full CORS configurations
  for PHP, nginx, and Apache (§5, including the null-origin exploit) and
  dependency-audit commands, supply-chain tools, and GitHub Actions / GitLab
  CI examples (§6). Open with `muse.read` when auditing server CORS config or
  the dependency pipeline.
