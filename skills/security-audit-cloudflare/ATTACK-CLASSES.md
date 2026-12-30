# Attack Classes

#### Attack classes — choose and split based on Phase 1

Select classes relevant to the application type — not every class applies to every codebase, and this list is a starting point; add application-specific classes from Phase 1 and split large codebases per subsystem. Frame work as finding, validating, fixing, and prioritizing vulnerabilities. Validation is source review and bounded local fixtures only — no payload chains, live availability tests, or action in shared environments.

Use `confirmed` only when source evidence and bounded validation establish the full boundary and meaningful result. Use `needs_validation` when a deployment, provider, platform, identity, or runtime fact is unavailable; state the missing fact and the safe owner-observed or local check that resolves it.

Eight ordinary classes apply to every reviewer. `More to check` bullets are selected by their `Signals:` words; full wording of those, Absent and uneven controls, Wildcard, and Obvious things is in the detail files at the end.

Companions by target: native/binary/kernel — C/C++/Rust-unsafe, kernel modules, parsers/decoders, FFI, concurrent runtimes, loaders, JITs, firmware; memory-safety, integer/ABI, concurrency, loader, privileged-interface classes [MEMORY-SAFETY-AND-BINARY.md](MEMORY-SAFETY-AND-BINARY.md); AI/LLM/agent — chatbots, RAG, persistent memory, tool-calling, MCP, prompt assembly, model-controlled actions; context, memory-poisoning, action-binding, tool-schema, MCP-identity, output classes [AI-AND-LLM.md](AI-AND-LLM.md); HTTP/web/identity — web apps, APIs, proxies, CDNs, gateways, custom HTTP parsers, sessions, CSRF, JWT, OAuth/OIDC, SAML, MFA, passkeys, recovery/linking, API keys, mTLS [WEB-PROTOCOL-AND-AUTH.md](WEB-PROTOCOL-AND-AUTH.md); client-side/browser — SPAs, extensions, webviews, service workers, browser storage, cross-window messaging, CORS, WebSockets, DOM rendering [CLIENT-SIDE.md](CLIENT-SIDE.md); supply-chain/release — dependency resolution, generated inputs, CI, release/signing/promotion, updates, plugins, extensions [SUPPLY-CHAIN-AND-RELEASE.md](SUPPLY-CHAIN-AND-RELEASE.md); cloud/deployment — IAM, IaC, containers/Kubernetes, service mesh, serverless/edge, ingress, provider events, runtime config [CLOUD-AND-DEPLOYMENT.md](CLOUD-AND-DEPLOYMENT.md); protocol/RPC/messaging — gRPC, GraphQL transports, Protobuf/Cap'n Proto/Thrift, custom protocols, queues, brokers, pub/sub, webhooks, streaming RPC [PROTOCOLS-RPC-AND-MESSAGING.md](PROTOCOLS-RPC-AND-MESSAGING.md); resource-exhaustion/availability — untrusted work consuming shared CPU, memory, disk, connections, workers, queues, quotas, operator spend [RESOURCE-EXHAUSTION-AND-AVAILABILITY.md](RESOURCE-EXHAUSTION-AND-AVAILABILITY.md); data-isolation/lifecycle — multi-tenant stores, caches/search, object links, analytics, export/backup, migration, deletion, retention, restore [DATA-ISOLATION-AND-LIFECYCLE.md](DATA-ISOLATION-AND-LIFECYCLE.md); desktop/mobile/local-IPC — native apps, deep links, webview bridges, exported components, privileged helpers, local daemons, Unix sockets/XPC/Binder/D-Bus [DESKTOP-MOBILE-AND-LOCAL-IPC.md](DESKTOP-MOBILE-AND-LOCAL-IPC.md).

**Injection** (subagent_type: `general`)
Trace untrusted input from entry point to dangerous sink: web (SQL, HTML, shell, templates, file paths, redirects, deserialization), libraries (unvalidated caller data — buffers, parsers, format strings), CLI (shell construction, paths, env interpolation), services (queries, serialization, log/LDAP/XPath injection), client-side (DOM XSS, prototype pollution, `postMessage` trust — see CLIENT-SIDE.md). Do not stop at direct paths: data stored safely then used dangerously elsewhere, injection through field names/keys/headers/metadata not just values, and into secondary systems (logs, caches, search indexes, analytics).

**Access control** (subagent_type: `general`)
Verify a caller cannot act outside its authority — not just that a check exists, but the *right* permission for the *right* resource via the *right* mechanism. Is there a path to the same state change checking a weaker permission? Can a request-body field override the restriction? Endpoints that authenticate but forget authorization? Multiple access paths with inconsistent checks? Bulk/batch/export/import enforcing per-item permissions? For complex models, split agents: auth bypass vs authorization logic.

**Resource and file handling** (subagent_type: `general`)
- Path traversal outside intended directories — symlinks, encoded sequences, null bytes
- SSRF to attacker-controlled URLs — redirects, DNS rebinding, URL parser differentials
- Unsafe deserialization, archive extraction (zip slip), temp file handling
- Memory safety if applicable: buffer overflows, use-after-free, integer overflow
- Race conditions on file operations (TOCTOU between check and use)

**Cryptography and secrets** (subagent_type: `general`)
- Weak randomness for tokens, keys, nonces; hardcoded secrets; secrets in logs, errors, URLs, client-visible responses
- Broken key derivation, missing HMAC verification, nonce reuse; timing side-channels on secret comparison
- Misused primitives: ECB, unauthenticated encryption, static IVs
- Crypto failure paths: does the error path fall back to no-crypto?

**Business logic** (subagent_type: `general`)
Hunt by hand; scanners cannot find these and they yield high impact. For each major workflow:
- **State machine violations**: Skip steps, go backwards, invalid state, replay a completed flow? Partial failure — step 2 of 3 fails, is step 1 rolled back?
- **Race conditions with business impact**: Concurrent check-then-act producing double-spend, double-approve, lost updates.
- **Numeric/quantity manipulation**: Negative, zero, overflow, precision loss, string/number coercion.
- **Access boundary violations**: Right check for the business rule? Input to one operation bypassing a restriction on another with the same effect?
- **Implicit trust assumptions**: Stored/config/plugin data assumed safe because "validated on the way in" — what if another path wrote it?
- **Time-based logic**: Expiry, scheduling, rate windows, clock skew, exact boundaries, timezone differences.
- **Plan and entitlement**: Paid features/add-ons/count limits read current server-side entitlement at the gate, atomic count check; downgrade/cancellation/seat transfer/failed payment ends every grant copy.
- **Default and fallback behavior**: Config missing, flag off, dependency unavailable, mid-migration.

**Feature abuse and data leakage** (subagent_type: `general`)
Legitimate features used for unintended purposes; design bugs, not only code:
- **Export/backup as exfiltration**: Export/snapshot/backup including data above the user's level, other users' data, deleted/draft/private content, pruned revision history.
- **Import/restore as injection**: Overwrite data, bypass validation, inject into collections without write access, weaker model than the UI.
- **Search/filter/sort as oracle**: Reveal inaccessible content; probe hidden statuses/roles/fields; sort by hidden field leaking via ordering.
- **Enumeration through side effects**: Error/timing/size/status differences for "does not exist" vs "no access"; enumeration via reset/invite/registration.
- **Preview/draft/staging leakage**: Preview tokens wider than one item; drafts via search/RSS/sitemaps/API listing; CDN serving private content publicly.
- **Notification/webhook as SSRF**: User-set URL fetched by server — validated against internal networks, including after redirect?

**Chained vulnerabilities and trust boundaries** (subagent_type: `general`)
Allowed behavior becomes a vulnerability when another component or lifecycle step relies on a stronger guarantee:
- **Multi-step boundary failures**: Map what a low-privilege principal may read/write/invoke/retain; connect only concrete outputs to later trust decisions; confirm each prerequisite.
- **Cross-component trust gaps**: Exact guarantee A produces vs what B assumes — truncation, coercion, normalization, tenant scope, plugin access.
- **Second-order use**: Field name becomes JSON path, slug becomes file path, escaped text enters raw rendering, stored string becomes URL/regex/template/policy.
- **Scope and capability growth**: Token/API-key/plugin/OAuth/MCP/AI capabilities broadening after delegation, refresh, caching, role change, composition; name the forbidden operation.
- **Timing and ordering**: Setup, migration, soft-delete, revoke/cache expiry, check/use, validate/consume windows; confirm stale state accepted before reporting.
- **Rollback and recovery**: Undelete/restore/rollback/cancellation apply current ownership, validation, authorization.
- **Values that a trusted hop sets**: Who sets each trusted header/metadata/claim/source address, and where not? Client, tenant, upstream, loop-back, or rewrite setting it first? Network location is not authentication.

**Absent and uneven controls** (subagent_type: `general`)
Start from a control that must be present and is not, or that one path applies and another does not — no line looks wrong. Before reading an implementation, write down the controls the entry point or option must have, then find the line applying each. Full text: ATTACK-CLASSES-EXTENDED.md.
- **Sibling comparison**: Same-work handlers/methods/message types/wrappers — compare authentication, authorization, validation, sanitizing, size/attempt limits; later siblings may never have come under the control.
- **One option, every path**: Each security option (proxy, resolution, TLS, host allow-list, redirect limit, timeout, strict/sandbox) reaches every transport/version/redirect/retry/fallback/fast path and survives copy/merge/clone/serialization, including dropped values.
- **Every path to the same effect**: Aliases, default/preview/version URLs, ports, protocols, API versions, rewrites, internal calls, direct origin — same authentication, policy, limits on the request finally received.
- **State that outlives its request**: Module variables, singletons, caches, pooled connections, async context, warm workers leaking identity/headers/tenant data to the next request; identity cleared on every exit; no-request handlers get their principal from where?
- **Limits on work before authentication**: Bounds on failed attempts, body/message/frame size, item count, nesting depth before the caller is known; name the secret/resource protected.
- **Values from the peer against local state**: Identifiers, indexes, lengths, sequence numbers, state names checked against what this side created, owns, or expects now — clients too.
- **Names that reach an interpreter**: Request-chosen sort/field/table/operator/direction/header/format names checked against registered names; value escaping does not protect a name.
- **Setup and first-run paths**: "Not set up" decision and action in separate steps (two requests both pass?); endpoint closed after setup on every route.
- **Helpers written for trusted input**: Operator-input parser/expander/loader/merge (env expansion, file inclusion, interpolation, wildcard) reused on package/request/peer data; name the convenience feature controlled.
- **Authority given to a callee**: Environment, descriptors, credentials, working directory, globals given to child/plugin/hook/template/sandbox vs what it needs.
- **Check and use on the same form**: Validated in one form, used in another; cite check and decode/normalize/resolve/serialize lines. Two components deciding on the same bytes agree on duplicates, encodings, case, Unicode, delimiters, empty/trailing parts; over-limit/unparseable content blocked, not passed.
- **Indirect reach of a filtered property**: Another element setting/aliasing/referencing the filtered property (binding targets, references, includes, prototypes, redirects).
- **Failure paths**: Error, timeout, absent/empty value, lost backing store — does the security decision deny? Check each `catch`, default, early return.

A finding needs a concrete boundary: caller, absent control, sibling/path that has it, result. Do not report an absent second layer when a cited control gives the same guarantee.

**More to check: API styles** (subagent_type: `general`)
- **Response field selection and property-level read policy**: Allowlisted output fields by role/operation/state, never whole model/related object.
  Signals: serializer, expand, projection, fields, select_related

**More to check: Authentication and identity** (subagent_type: `general`)
- **Credentials across redirect and connection reuse**: Drop auth/cookies/host creds/client certs when host/scheme/port changes; reuse pooled connections only for same credential+peer.
  Signals: redirect, follow_redirects, authorization, keepalive, proxy
- **Canonical identifiers**: One canonical case/Unicode form at registration, lookup, cache key.
  Signals: casefold, normaliz, nfkc, unicode, lowercase

**More to check: Authorization and isolation of data** (subagent_type: `general`)
- **Property-level read exposure**: Each returned property passes role policy after aliases resolve; object check != field check.
  Signals: serializer, resolver, projection, graphql, field
- **Property-level write allowlist**: Per-role writable-property allowlist; aliases/old names/embedded objects reach same decision.
  Signals: permit, fillable, guarded, mass_assign, nested_attributes, patch

**More to check: Business rules and abuse of value** (subagent_type: `general`)
- **Server recomputation of price and quote at commit**: Recompute amounts/tax/shipping/currency server-side from trusted IDs + one quote version; checked decimals, bounds, merged duplicates, reprice on change.
  Signals: price, quote, amount, tax, currency, checkout
- **Payment event binding and balanced lifecycle**: Events authenticated, deduplicated, matched by reference/amount/currency; forward-only lifecycle; refunds/credits <= captured.
  Signals: payment, refund, dispute, payout, chargeback
- **Atomic benefit redemption**: Check+consume one atomic write bound to principal/transaction/stacking/expiry/cap; refund/cancel reverses benefit.
  Signals: coupon, voucher, gift, reward, redeem, promo
- **Approval bound to the executed operation**: Immutable digest of requester/subject/resource/action/amount/scope/version as approved; no later edits, no self-approval, consume once.
  Signals: approv, sign_off, consent, requester
- **Outbound message limits and consent**: Cumulative limit per canonical actor/recipient/template before enqueue on every route; consent checked; deliveries bounded.
  Signals: sms, email, sendmail, send_mail, notification, invit
- **Server-side challenge and risk-decision verification**: Verify server-side before effect, bound action/hostname/actor, once+fresh, error/timeout denies, every route.
  Signals: captcha, turnstile, siteverify, challenge, risk_score
- **Aggregate bounds on bulk reads**: Cap page size/total reach; same minimized fields everywhere; count cumulative reads per actor across routes.
  Signals: page_size, per_page, max_results, bulk, pagination

**More to check: Cryptography, secrets, and certificates** (subagent_type: `general`)
- **Password verifier storage**: Dedicated hashing, unique salt, current cost/memory, rehash on login, no fast/legacy fallback.
  Signals: password, bcrypt, argon2, scrypt, pbkdf2, md5
- **Cryptographic context binding**: AAD/domain label binds key version/tenant/recipients/purpose/protocol; authenticated envelope; cross-context objects rejected.
  Signals: aad, associated_data, encrypt, decrypt, envelope, key_id
- **Uniform cryptographic failure and compression**: Tag check before padding/parse/decompress; identical failure status/body/connection; never compress secrets with lower-trust input.
  Signals: decrypt, padding, mac, compress, gzip
- **Algorithm and parameter allowlist**: All algorithms/modes/padding/key/tag sizes incl. defaults/aliases via one allowlist; nothing peer/header/record-selected outside it.
  Signals: algorithm, cipher, sha1, md5, ecb
- **Effective entropy of generated values**: System generator, no caller seed; enough bits after truncation/encoding; no modulo bias/fork-copied state.
  Signals: random, uuid, nonce, seed, entropy
- **Verified object is the consumed object**: Consume exact verified bytes/object; no reparse/reserialize/refetch; reject duplicate keys/non-canonical encodings.
  Signals: verify, signature, jws, canonical, reserializ
- **In-repo primitive implementations**: Validate points/parameters, no secret-dependent branch/index/exit, pass test vectors, else maintained pinned provider.
  Signals: curve, bigint, montgomery, scalar, ecdsa, ed25519

**More to check: Deployment and exposed services** (subagent_type: `general`)
- **Retired and shadow API routes**: Old/preview/staging/introspection routes owned, same auth/limits as current; retired unrouted at gateway+origin.
  Signals: v1, legacy, deprecated, staging, introspection, swagger
- **Sample and default content in release builds**: No sample/demo/example/default principals in release; reset restores no default credential/setup.
  Signals: sample, demo, default_password, seed, fixture
- **Mode flags as security gates**: Trace flag setter/evaluation/unset value (Express env, not-production = on when NODE_ENV unset) and shipped staging/preview/test/self-hosted builds; dev-only code excluded or authorized.
  Signals: dev, meta, node_env, is_dev

**More to check: Exposure of data** (subagent_type: `general`)
- **Access control: field-level authorization of sent data**: Explicit recipient-authorized field allowlist in serializers/selectors/resolvers/formats/errors/emails/webhooks, never whole object; compare siblings.
  Signals: serializer, to_json, response, webhook, payload
- **Obvious things: source maps and diagnostic build output**: Exclude source maps/manifests/profilers/management endpoints from production or authorize readers; old slots unreachable.
  Signals: sourcemap, source_map, devtool, actuator, profiler

**More to check: Files, parsers, and serialization** (subagent_type: `general`)
- **XML external resource resolution**: DTD/external entities/schemas/XInclude/stylesheet/document/extension functions off or denying resolver; verify pinned defaults.
  Signals: xml, dtd, entity, xinclude, xslt, lxml, saxparser
- **Object deserialization of untrusted bytes**: Data-only format or closed type allowlist only (format list in detail file); library gadgets suffice.
  Signals: deserializ, unserialize, pickle, marshal, loads, read_object, object_input_stream, binary_formatter, type_name_handling, auto_type, phar
- **Signed serialized state with a known key**: Deployment-unique key absent from repo/samples/images/defaults; verify before decode; ViewState MAC off needs no key.
  Signals: viewstate, machine_key, validation_key, decryption_key, secret_key, itsdangerous, cookies_serializer, session_serializer
- **Rooted and device path components**: Reject rooted/drive-relative/share/device/extended-length/alternate-stream/pseudo-file components before join, all platforms.
  Signals: filepath, path_join, drive, unc, win32
- **Caller-selected file targets**: Opaque ID/allow-listed handle, resolved to authorized object, checked at use by consuming process — even without traversal.
  Signals: filename, file_path, filepath, sendfile, send_file
- **One file-type decision**: One decoded-content decision governs acceptance/storage/serving; reject ambiguous/trailing; fixed type + no-sniff + attachment.
  Signals: mime, content_type, magic, extension, upload, sniff
- **Uploads that the server runs or includes**: Outside script-handler roots, no .htaccess/web.config/.user.ini read there; case-insensitive allowlist on every extension; declared type is not a check; never reaches include/template/class loader.
  Signals: upload, move_uploaded_file, htaccess, pathinfo, document_root, multipart, multer
- **Active content in exported files**: Force literal text; no formula/link/external reference active after whitespace/locale/conversion/round-trip.
  Signals: csv, xlsx, ics, vcard, spreadsheet
- **Filename lifecycle**: Generated storage ID; display name normalized once, collision/reserved/truncation checks, encoded per header/log/command/UI.
  Signals: filename, original_name, originalname, content_disposition, upload
- **File creation permissions and placement**: Mode/owner restrictive at creation; reset inherited ACLs/modes; backups/exports never under served/shared root.
  Signals: chmod, umask, mkstemp, o_creat, backup, permission

**More to check: Firmware and devices** (subagent_type: `general`)
- **Debug and manufacturing capability in production builds**: Disabled or device-bound per-operation authorization; lifecycle gate no boot/strap/maintenance can reverse.
  Signals: jtag, uart, swd, manufactur, fuse, debug
- **Secret-independent and fault-tolerant security decisions**: No secret-dependent branch/index/loop; fail-default non-trivial encoding, checked twice before transition.
  Signals: memcmp, constant_time, glitch, fault, boot
- **Presence and interlock inputs**: Unwritable, fresh-per-action signals; lost/stale selects denied/safe state.
  Signals: interlock, presence, actuator, button, unlock

**More to check: Interpreters and injection** (subagent_type: `general`)
- **Option injection in argument vectors**: Values never read as option/subcommand/response file; end-of-options marker, fixed options, validated positionals.
  Signals: exec, spawn, subprocess, argv, child_process
- **Command strings passed to a shell**: Lower-trust values as separate arguments/env, never in shell string; quoting controls one POSIX argument only, homemade quoting is not a control.
  Signals: shell, popen, passthru, shlex, subprocess, child_process, exec
- **Formula cells in exports**: Literal-text encoding after whitespace/control/delimiter/locale shifts; string cells, never formula cells.
  Signals: csv, xlsx, spreadsheet, cell, formula
- **Mail, outbound header, and line-protocol writers**: Structured library; reject line breaks/delimiters after final decoding; server-owned header names/commands.
  Signals: smtp, mail, header, crlf, recipient, subject
- **Operator objects and raw fragments in query builders**: Scalars of expected type or closed-schema members only; reject operator keys/nested objects/raw fragments/pipeline stages.
  Signals: mongo, aggregate, knex, sequelize, elasticsearch, raw_query
- **Expression engines and generated code**: Server-owned program text/nodes; lower-trust data as typed variables, no host/reflection/method access.
  Signals: eval, expression, compile, ast, spel, ognl, mvel
- **Template source from input**: Server-owned template file/constant, input only as context; tenant templates sandboxed, no host objects/helpers.
  Signals: template, render_template_string, jinja, erb, handlebars, mustache, velocity, freemarker, thymeleaf, twig
- **Output-context encoding in server templates**: Autoescape on; raw helpers only server-owned/sanitized markup; per-context encoders (script/attribute/URL/CSS), URL scheme allowlist.
  Signals: autoescape, mark_safe, html_safe, safe, markup, dangerously_set_inner_html, sanitiz
- **Names resolved by the runtime**: Closed caller-specific registry; remote loading/protocol handlers/internal-name fallback off.
  Signals: reflect, for_name, autoload, jndi, extract, class_loader
- **Directory filters and distinguished names**: Library builders; filter escaping != name-component escaping; fixed attribute/control map.
  Signals: ldap, dn, filter, directory, active_directory
- **Format and pattern text from input**: Constant/server-owned format/pattern; input typed or literal-quoted, server-owned flags/replacement; check indexing/traversal/match semantics.
  Signals: regex, reg_exp, sprintf, format_string, pattern
- **Log record structure**: No record-boundary/field-overwrite/terminal bytes from lower-trust values; automation on authenticated metadata, not message text.
  Signals: logger, logging, syslog, audit, log_entry

**More to check: Outbound requests between services** (subagent_type: `general`)
- **Credential bound to the destination**: Remove/recompute on scheme/host/port change at redirect/retry/re-parse; signature binds canonical authority.
  Signals: authorization, redirect, proxy, signature, sigv4
- **Derived fetches of renderers and importers**: Every derived request passes top-level destination policy via interception or network isolation.
  Signals: puppeteer, playwright, headless, wkhtmltopdf, render, pdf
- **Stored delivery destinations**: Policy on effective address at each delivery/retry/replay; queued jobs invalidated on update/disable/delete/transfer; verified host = delivery host.
  Signals: webhook, callback, delivery, retry, destination
- **Address classification, not host text**: Classify parsed binary address incl. mapped/translated IPv6, zone IDs, non-decimal IPv4; reject userinfo/repeated encoding/ambiguous delimiters.
  Signals: ipaddress, ip_address, private, loopback, cidr, ssrf
- **Scheme, handler, port, and socket selection**: Scheme allow-list incl. redirects; unused handlers off; input selects no port/socket/proxy target outside fixed set.
  Signals: scheme, protocol, curl, socket_path, gopher, port
- **Approved address is the connected address**: Approve every A/AAAA; connect to approved address or recheck at connect, incl. proxies/retries/pools.
  Signals: dns, lookup, getaddrinfo, connect, rebind, resolve

**More to check: Protocols and messaging** (subagent_type: `general`)
- **TLS negotiation and endpoint identity**: Chain+name validation, minimum version, mandatory upgrade discarding buffered plaintext, resumption bound to validated identity.
  Signals: tls, ssl, starttls, hostname, cipher, resumption
- **Resolved names as trust decisions**: Use exact checked address; reconnects re-apply policy; identity never from name lookup.
  Signals: reverse_dns, gethostbyaddr, ptr, reconnect, lookup

**More to check: Sandboxes and untrusted code** (subagent_type: `general`)
- **Restricted interpreter object graph**: Nothing passed in reaches host constructors/prototypes/reflection/native bindings; explicit module map; OS boundary confines process.
  Signals: vm, sandbox, realm, isolate, quickjs

**More to check: Smart contracts and consensus** (subagent_type: `general`)
- **Signed-digest domain binding and signer counting**: Bind chain/contract/action/signer nonce/expiry unambiguously; atomic nonce consumption; reject malleable forms; count each current signer once.
  Signals: ecrecover, eip712, nonce, permit, signature, threshold
- **Rounding direction and ledger conservation**: Multiply before dividing, explicit decimal scales, round against caller, credit measured balance change, donation-proof internal pricing.
  Signals: shares, decimals, round, total_assets, mul_div
- **Contract caller checks and initializer closure**: Check immediate caller, never tx.origin, before mutation on all entries; initializers atomic, disabled on implementations, version-guarded.
  Signals: only_owner, onlyowner, initializer, upgradeable, payable
- **Commit before external call; check call result**: Commit state first or lock all entries+pricing views; check every result, failure reverts accounting.
  Signals: reentran, non_reentrant, safe_transfer, external_call
- **Participant-movable price, power, entropy, and order**: Price freshness/round/decimals/deviation; earlier voting snapshot; no block-field entropy; caller minimum outcome+deadline.
  Signals: oracle, price, twap, slippage, deadline, votes
- **Upgrade layout, delegated target, and address code identity**: Fixed authorized target set; keep storage order/namespaces; bind deployer+salt+code hash, not code size.
  Signals: delegatecall, implementation, create2, extcodesize, storage_slot, proxy

**Wildcard** (subagent_type: `general`)
No category: vulnerabilities outside the standard classes, in boring/disconnected code and incomplete/experimental/compatibility/fallback features, under the same boundary and validation requirements. Full prompts: ATTACK-CLASSES-EXTENDED.md. Starting points, not limits: strangest code; half-finished features; API calls the frontend never makes; hidden endpoints/parameters/headers in routes/middleware/config; undesigned feature mixes (localization+preview+caching, import+plugins+webhooks, OAuth+impersonation+API keys); git history (reverted fixes, commented-out auth, removed secrets); valid-account effects on others/integrity/availability/operator cost; irreversible operations bound to final principal/action/resource; environment assumptions (local DB, clock, DNS, case-sensitive filesystem); what tests do not test. Pursue anomalies until the invariant is settled; verify safety comments; read `temp`/`hack`/`legacy` closely.

**Obvious things** (subagent_type: `general`)
Thorough, literal basic-exposure checklist — check every item, report each result; full text: ATTACK-CLASSES-EXTENDED.md. Hardcoded/default secrets; security TODO/FIXME/HACK; debug/dev enableable in production (env/query/header); test/seed credentials in production; unprotected debug/admin/test/status/health/metrics/env/config endpoints; checked-in env/credential/key files; `.gitignore` coverage; pinned dependencies/known CVEs; dynamic `eval`/`exec`/`Function`/`vm`/import; CORS wildcard with credentials; cookie `HttpOnly`/`Secure`/`SameSite`; open redirects; TLS enforcement; production stack traces/internal paths/SQL errors.

**Important**: Verify the full code path, not surface appearance. A flag is not a finding — trace the impact (does the cookie hold sensitive data JS does not need? is the error field populated with sensitive data?).

## Detail Files

- [ATTACK-CLASSES-MORE-TO-CHECK.md](ATTACK-CLASSES-MORE-TO-CHECK.md) — full wording of the first 37 `More to check` bullets (API styles through Firmware and devices), same order. Open with `muse.read` when a terse rule leaves a case undecided, or for the deserialization format/gadget list.
- [ATTACK-CLASSES-MORE-TO-CHECK-2.md](ATTACK-CLASSES-MORE-TO-CHECK-2.md) — full wording of the last 27 `More to check` bullets (Interpreters and injection through Smart contracts), same order. Open with `muse.read` for those groups.
- [ATTACK-CLASSES-EXTENDED.md](ATTACK-CLASSES-EXTENDED.md) — full Absent and uneven controls, Wildcard, and Obvious things. Open with `muse.read` when assigning one of those classes or a condensed bullet leaves a case undecided.
- Companion files listed at the top — open the one matching the target alongside the ordinary classes.
