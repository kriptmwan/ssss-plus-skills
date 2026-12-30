# Attack Classes — More to Check (full text)

Full wording of the first 37 of the 64 `More to check` bullets (API styles through Firmware and devices), whose names, `Signals:` lines, and terse rules stay in [ATTACK-CLASSES.md](ATTACK-CLASSES.md), where `attack-classes.cjs` selects them by signal words for reviewer packets. The remaining 27 bullets are in [ATTACK-CLASSES-MORE-TO-CHECK-2.md](ATTACK-CLASSES-MORE-TO-CHECK-2.md). Open this file when a selected bullet's terse rule is not enough: gadget/format lists, platform cases, and exact conditions live here. Group and bullet order match the main file.

**More to check: API styles** (subagent_type: `general`)
- **Response field selection and property-level read policy**: Serializers, projections, and include, expand, or field-selection parameters on list, detail, search, error, and legacy responses. Output fields must come from an allowlist chosen by caller role, operation, and object state; returning the whole model or a related object is a defect when it holds a protected property.
  Signals: serializer, expand, projection, fields, select_related

**More to check: Authentication and identity** (subagent_type: `general`)
- **Credentials across redirect and connection reuse**: Outbound HTTP clients, proxies, and fetch helpers at each redirect, retry, and protocol fallback: authorization headers, cookies, stored host credentials, and client certificates must be dropped when the host, scheme, or port changes, and a pooled connection must be reused only for the same credential and peer identity.
  Signals: redirect, follow_redirects, authorization, keepalive, proxy
- **Canonical identifiers**: Identifier comparison must use one canonical case and Unicode form at registration, lookup, and cache key.
  Signals: casefold, normaliz, nfkc, unicode, lowercase

**More to check: Authorization and isolation of data** (subagent_type: `general`)
- **Property-level read exposure**: Response serializers, projections, field selectors, GraphQL selection sets, and computed fields: each property returned must pass a property policy for the caller's role, applied after field names and aliases resolve. An object-level check does not authorize every field of that object.
  Signals: serializer, resolver, projection, graphql, field
- **Property-level write allowlist**: Request binders, patch handlers, ORM bulk updates, nested attributes, and import rows: a server-side allowlist of writable properties for each role must apply. Aliases, old field names, and embedded objects must reach the same property decision as the canonical field.
  Signals: permit, fillable, guarded, mass_assign, nested_attributes, patch

**More to check: Business rules and abuse of value** (subagent_type: `general`)
- **Server recomputation of price and quote at commit**: Order, invoice, and transfer commit code: amounts, quantities, tax, shipping, and currency must be recomputed on the server from trusted item identifiers and one stored quote version, with checked decimal arithmetic, sign and maximum bounds, merged duplicate lines, and repricing when destination, currency, or exemption changes.
  Signals: price, quote, amount, tax, currency, checkout
- **Payment event binding and balanced lifecycle**: Payment provider callbacks and refund, dispute, and payout handlers: each event must be authenticated, deduplicated, and matched to one transaction by reference, amount, and currency; lifecycle state must only move forward; cumulative refunds and credits must never exceed the captured amount.
  Signals: payment, refund, dispute, payout, chargeback
- **Atomic benefit redemption**: Coupon, voucher, gift-card, reward, and credit redemption code: the eligibility check and the consumption must be one atomic write bound to principal, transaction, stacking group, expiry, and lifetime cap; refund or cancellation of the qualifying transaction must reverse the benefit.
  Signals: coupon, voucher, gift, reward, redeem, promo
- **Approval bound to the executed operation**: Approval, consent, and multi-party sign-off records in ordinary workflows: the executor must act on an immutable digest of requester, subject, resource, action, amount, scope, and version as rendered to the approver, reject later edits, reject the requester as approver, and consume the approval once.
  Signals: approv, sign_off, consent, requester
- **Outbound message limits and consent**: Handlers where a lower-trust action sends email, SMS, push, invitations, or notifications: a cumulative limit keyed on canonical actor, recipient, and template must apply before enqueue on every equivalent route, recipient consent or verification must be checked, and deliveries per trigger must be bounded.
  Signals: sms, email, sendmail, send_mail, notification, invit
- **Server-side challenge and risk-decision verification**: Challenge, bot-check, and risk-decision verification: the proof must be verified on the server before the protected effect, bound to the expected action, hostname, and actor, accepted once and only while fresh, and a verifier error or timeout must deny, on every route to that effect.
  Signals: captcha, turnstile, siteverify, challenge, risk_score
- **Aggregate bounds on bulk reads**: List, search, export, and profile routes: page size and total reach must be capped on the server, every representation of a record must return the same minimized fields, and cumulative reads must be counted per canonical actor across equivalent routes, not per route or per request.
  Signals: page_size, per_page, max_results, bulk, pagination

**More to check: Cryptography, secrets, and certificates** (subagent_type: `general`)
- **Password verifier storage**: Password verifier creation, login verification, and migration code: each must call a dedicated password-hashing function with a unique random salt, store algorithm and cost parameters at current work and memory settings, rehash on login, and keep no fast-digest or legacy verifier as fallback.
  Signals: password, bcrypt, argon2, scrypt, pbkdf2, md5
- **Cryptographic context binding**: Every encryption, decryption, signing, and verification call: associated data or a domain-separation label must bind key version, tenant, recipient set, purpose, and protocol, with envelope metadata authenticated, so the receiver rejects a valid object moved to another context or key-identifier scope.
  Signals: aad, associated_data, encrypt, decrypt, envelope, key_id
- **Uniform cryptographic failure and compression**: Decrypt and verify failure handlers, and any compression before encryption: the tag check must precede padding removal, parsing, or decompression; all failure causes must give one identical status, body, and connection behavior; secrets must not be compressed together with lower-trust input.
  Signals: decrypt, padding, mac, compress, gzip
- **Algorithm and parameter allowlist**: Every algorithm, mode, padding, key-size, and tag-length argument, including provider defaults and alias strings: each must resolve through one allowlist that excludes obsolete digests and ciphers, short keys, legacy padding, and truncated tags; no peer, header, or stored record may select outside it.
  Signals: algorithm, cipher, sha1, md5, ecb
- **Effective entropy of generated values**: Token, code, and key generation through to the final stored or sent string: the value must come from the system generator with no caller-managed seed, keep enough bits after truncation and encoding for its lifetime and attempt limit, and avoid modulo bias and generator state copied across fork.
  Signals: random, uuid, nonce, seed, entropy
- **Verified object is the consumed object**: Code that runs after signature verification on any signed format: the consumer must use the exact bytes or typed object the verifier returned, with no second parse, reserialization, or separate fetch of detached content, and the parser must reject duplicate keys and non-canonical encodings.
  Signals: verify, signature, jws, canonical, reserializ
- **In-repo primitive implementations**: In-repo or vendored implementations of ciphers, curves, big-number arithmetic, and signature math: they must validate points and parameters, contain no branch, table index, or early exit that depends on secret data, and pass published test vectors; otherwise require a maintained, version-pinned provider.
  Signals: curve, bigint, montgomery, scalar, ecdsa, ed25519

**More to check: Deployment and exposed services** (subagent_type: `general`)
- **Retired and shadow API routes**: Look at gateway and router tables for old versions, preview or staging hosts, and schema or introspection routes. Each routed version must have a current owner and the same authentication, authorization, and limits as the current version; retired versions must be unrouted at gateway and origin.
  Signals: v1, legacy, deprecated, staging, introspection, swagger
- **Sample and default content in release builds**: Look at release images, packaging, and reset or clone paths. Sample applications, demo tenants, example configurations, and default principals must be absent from release builds, and a reset must not restore a default credential or reopen setup on a reachable listener.
  Signals: sample, demo, default_password, seed, fixture
- **Mode flags as security gates**: Each route, authentication bypass, seed user, debug tool, or weaker setting that a mode flag turns on (`import.meta.env.DEV`, a `NODE_ENV` check, `app.get('env')`, `settings.DEBUG`, a `dev` profile, `cfg!(debug_assertions)`): the name of the flag is not its condition. Trace what sets the flag, when it is evaluated, and its value when unset (Express `env` and a check for not `production` are on when `NODE_ENV` is unset). Check which shipped builds and deployments turn it on, such as staging, preview, test, or self-hosted ones. Report when a lower-trust caller reaches a privileged action, sensitive data, or a weakened control there; dev-only code must be left out of the shipped build and routes, or require authorization.
  Signals: dev, meta, node_env, is_dev

**More to check: Exposure of data** (subagent_type: `general`)
- **Access control: field-level authorization of sent data**: Response serializers, include/expand selectors, graph resolvers, alternate formats and API versions, error bodies, emails, and webhook payloads: each must build output from an explicit field allowlist authorized for the recipient, never from the whole hydrated object. Compare sibling serializers of the same record for extra fields.
  Signals: serializer, to_json, response, webhook, payload
- **Obvious things: source maps and diagnostic build output**: Production build and bundler configuration, static-asset publish steps, and framework diagnostic settings: source maps with embedded original sources, build manifests, profilers, and management endpoints. Production output must exclude them, or serve them only behind reader authorization, and old deployment slots must not keep them reachable.
  Signals: sourcemap, source_map, devtool, actuator, profiler

**More to check: Files, parsers, and serialization** (subagent_type: `general`)
- **XML external resource resolution**: Every XML parser, schema validator, and stylesheet transformer that receives untrusted documents: DTD processing, external entities, external schemas, XInclude, stylesheet imports, document functions, and extension functions must be disabled or routed through a denying resolver. Verify the library defaults at the pinned version.
  Signals: xml, dtd, entity, xinclude, xslt, lxml, saxparser
- **Object deserialization of untrusted bytes**: Decoders that build any type from request, cookie, cache, queue, or file bytes: Java `readObject`, `XMLDecoder`, XStream, and SnakeYAML; PHP `unserialize`, and file calls on `phar://` paths before PHP 8.0; Ruby `Marshal.load` and unsafe `YAML.load`; Python `pickle`, `shelve`, `torch.load`, `joblib`, and unsafe `yaml.load`; .NET `BinaryFormatter` and `LosFormatter`; JSON type tags (Jackson default typing, Json.NET `TypeNameHandling`, fastjson `autoType`). Lower-trust bytes must reach only a data-only format or a closed type allowlist; the gadget classes of the libraries are enough.
  Signals: deserializ, unserialize, pickle, marshal, loads, read_object, object_input_stream, binary_formatter, type_name_handling, auto_type, phar
- **Signed serialized state with a known key**: State that the server signs and gives to the client (ASP.NET ViewState, Rails cookies, Flask and Django signed sessions): the key must be unique to the deployment and absent from the repository, samples, images, and framework defaults, and the signature must be checked before decoding; ViewState with the MAC off needs no key. A known key with a decoder that builds types runs code; with a data-only decoder it forges the session.
  Signals: viewstate, machine_key, validation_key, decryption_key, secret_key, itsdangerous, cookies_serializer, session_serializer
- **Rooted and device path components**: Each path join that takes a caller-supplied component: on every supported platform, rooted, drive-relative, network-share, device, extended-length, alternate-stream, and pseudo-file names must be rejected before the join, because many join functions discard the base when the component is rooted.
  Signals: filepath, path_join, drive, unc, win32
- **Caller-selected file targets**: Every request or stored field that names a file to read, write, delete, include, or load, even with no traversal: the value must be an opaque identifier or allow-listed handle, resolved to an object the caller is authorized for, and checked at use time by the consuming process.
  Signals: filename, file_path, filepath, sendfile, send_file
- **One file-type decision**: Each place that decides a file's type (extension, declared type, leading bytes, successful parse, response header): one decision from decoded content must govern acceptance, storage, and serving. Ambiguous or trailing content is rejected, and responses carry a fixed type, a no-sniff header, and attachment disposition.
  Signals: mime, content_type, magic, extension, upload, sniff
- **Uploads that the server runs or includes**: Upload handlers and their target directories: stored files and extracted archives must be outside every root where a handler maps script extensions (`.php`, `.phtml`, `.phar`, `.jsp`, `.aspx`, `.cgi`), and the server must not read `.htaccess`, `web.config`, or `.user.ini` there. The check is an allowlist, without case, on every extension of the final decoded name; the declared content type is not a check. A path that an upload controls must not reach `include`, `require`, a template render, or a class loader.
  Signals: upload, move_uploaded_file, htaccess, pathinfo, document_root, multipart, multer
- **Active content in exported files**: Every exporter that writes user-controlled fields to spreadsheet, delimited, calendar, contact, or document formats: the final serializer must force each field to literal text, so that no formula prefix, link, or external reference is active after leading whitespace, locale delimiters, conversion, or a round-trip import.
  Signals: csv, xlsx, ics, vcard, spreadsheet
- **Filename lifecycle**: The client-supplied filename through its whole life: storage must use a generated identifier. The display name is normalized once, with collision checks for case, Unicode form, reserved names, trailing dots, and truncation, and is encoded for each download header, log, command, and UI use.
  Signals: filename, original_name, originalname, content_disposition, upload
- **File creation permissions and placement**: Each call that creates, copies, restores, or backs up a sensitive file: the restrictive mode and owner must be set at creation, not after. Inherited ACLs and preserved modes are reset, and backups, editor files, and exports are never placed under a served or shared root.
  Signals: chmod, umask, mkstemp, o_creat, backup, permission

**More to check: Firmware and devices** (subagent_type: `general`)
- **Debug and manufacturing capability in production builds**: Debug-port, serial-console, and manufacturing-command configuration in production builds: each capability must be disabled or require device-bound authorization per operation, and must be gated on a lifecycle state that no boot mode, strap, or maintenance command can move back.
  Signals: jtag, uart, swd, manufactur, fuse, debug
- **Secret-independent and fault-tolerant security decisions**: Verification and secret-handling routines in boot, authentication, and cryptographic code: branches, table indexes, and loop lengths must not depend on secrets; pass/fail results must default to failure, use non-trivial encoded values, and be checked more than once before a security transition.
  Signals: memcmp, constant_time, glitch, fault, boot
- **Presence and interlock inputs**: Handlers that reset, recover, unlock, override an interlock, or enable an actuator: presence and interlock inputs must come from signals that software and the command channel cannot write, must be fresh for that one action, and must select the denied or safe state when lost or stale.
  Signals: interlock, presence, actuator, button, unlock

## Detail Files

- [ATTACK-CLASSES.md](ATTACK-CLASSES.md) — the main file: ordinary classes, terse `More to check` rules with `Signals:` lines, Wildcard and Obvious things condensed. Open with `muse.read` first; come here for full bullet wording.
- [ATTACK-CLASSES-MORE-TO-CHECK-2.md](ATTACK-CLASSES-MORE-TO-CHECK-2.md) — full wording of the remaining `More to check` groups: Interpreters and injection, Outbound requests, Protocols and messaging, Sandboxes, Smart contracts. Open with `muse.read` for those groups.
- [ATTACK-CLASSES-EXTENDED.md](ATTACK-CLASSES-EXTENDED.md) — full Absent and uneven controls, Wildcard, and Obvious things. Open with `muse.read` when assigning one of those classes.
