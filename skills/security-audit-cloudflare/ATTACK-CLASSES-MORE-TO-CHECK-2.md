# Attack Classes — More to Check 2 (full text)

Full wording of the last 27 of the 64 `More to check` bullets (Interpreters and injection through Smart contracts and consensus), whose names, `Signals:` lines, and terse rules stay in [ATTACK-CLASSES.md](ATTACK-CLASSES.md), where `attack-classes.cjs` selects them by signal words for reviewer packets. The first 37 bullets are in [ATTACK-CLASSES-MORE-TO-CHECK.md](ATTACK-CLASSES-MORE-TO-CHECK.md). Open this file when a selected bullet's terse rule is not enough. Group and bullet order match the main file.

**More to check: Interpreters and injection** (subagent_type: `general`)
- **Option injection in argument vectors**: Process calls that place request, file, or stored values in an argument array: a value must not be read as an option, subcommand, or response file. Require an end-of-options marker, a fixed option set, and validated positionals. An argument array without these is not a control.
  Signals: exec, spawn, subprocess, argv, child_process
- **Command strings passed to a shell**: Calls that give one command string to a shell or a word splitter (`sh -c`, `cmd /c`, `shell=True`, `system`, `popen`, backticks, `child_process.exec`, `spawn` with `shell: true`, `Runtime.exec` with one string, a batch-file target): lower-trust values go in as separate arguments or environment values, never into the string. The quoting function of the platform (`shlex.quote`, `escapeshellarg`) is a control only for one whole argument of a POSIX shell; a homemade quoting function is not a control.
  Signals: shell, popen, passthru, shlex, subprocess, child_process, exec
- **Formula cells in exports**: Writers of CSV and spreadsheet exports: each cell from stored or imported data must be encoded as literal text for the target spreadsheet, also after leading whitespace or control characters and after delimiter or locale conversion. Native spreadsheet formats must write string cells, never formula cells.
  Signals: csv, xlsx, spreadsheet, cell, formula
- **Mail, outbound header, and line-protocol writers**: Code that composes mail (recipients, subject, display names, custom headers), outbound request headers, or commands for a line-based backend protocol: fields must pass through a structured address, header, or framing library; line breaks and delimiters are rejected after final decoding; header names and commands are server-owned.
  Signals: smtp, mail, header, crlf, recipient, subject
- **Operator objects and raw fragments in query builders**: Filter, sort, projection, and relation inputs passed to a document store, query builder, or search, graph, or analytics client: each must be a scalar of the expected type or a member of a closed schema. Reject caller-supplied operator keys, nested objects, raw fragments, and pipeline stages.
  Signals: mongo, aggregate, knex, sequelize, elasticsearch, raw_query
- **Expression engines and generated code**: Calls that evaluate or compile expressions, rules, workflow conditions, syntax trees, or source text written to disk and loaded later: the program text and tree nodes must be server-owned. Lower-trust data, including model or converter output, enters only as typed variables, without host-object, reflection, or method access.
  Signals: eval, expression, compile, ast, spel, ognl, mvel
- **Template source from input**: Calls that compile or render a template from a string (`render_template_string`, Jinja `from_string`, Jinja, Mako, or Django `Template(...)`, Go `template.New(...).Parse`, `Handlebars.compile`, `ERB.new`, Velocity `evaluate`, Freemarker, a Spring view name or Thymeleaf fragment from input): the template text must be a server-owned file or constant, and lower-trust text enters only as a context variable. Where tenants edit templates, the engine sandbox must be on and block host objects and helpers that reach them.
  Signals: template, render_template_string, jinja, erb, handlebars, mustache, velocity, freemarker, thymeleaf, twig
- **Output-context encoding in server templates**: Server-rendered views: autoescape must be on for every template that emits markup, and each raw helper (`|safe`, `mark_safe`, `Markup(...)`, `html_safe`, `raw`, `{{{ }}}`, `{!! !!}`, Go `template.HTML` or `text/template` for HTML, `v-html` or `dangerouslySetInnerHTML` in server rendering) gets only server-owned or sanitized markup. HTML escaping does not protect a value in a script block, an event or unquoted attribute, a URL, or CSS: each needs the encoder of its context, and a URL needs a scheme allowlist that blocks `javascript:`.
  Signals: autoescape, mark_safe, html_safe, safe, markup, dangerously_set_inner_html, sanitiz
- **Names resolved by the runtime**: Class, module, include, callback, variable, and naming-lookup strings that the runtime resolves (reflection, autoload, include paths, directory or naming lookups, variable extraction, configuration keys): each name must map through a closed caller-specific registry. Remote loading, protocol handlers, and fallback into internal names must be off.
  Signals: reflect, for_name, autoload, jndi, extract, class_loader
- **Directory filters and distinguished names**: Directory search filters and distinguished names built from usernames, group names, or synced identity fields: use the library's filter and name builders. Filter escaping must not be applied to a name component, or the reverse. Attribute names and controls come from a fixed map.
  Signals: ldap, dn, filter, directory, active_directory
- **Format and pattern text from input**: Format strings and regular-expression patterns: the format or pattern text must be constant or server-owned. Lower-trust text enters only as a typed argument or literal-quoted at the engine boundary, with server-owned flags and replacement syntax. Check argument indexing, attribute traversal, and match semantics, not only cost.
  Signals: regex, reg_exp, sprintf, format_string, pattern
- **Log record structure**: Log calls and structured-log field merges: lower-trust values must not create a record boundary, overwrite a fixed field such as severity or source, or carry terminal control bytes. Alerting and automation that read logs must act on authenticated event metadata, not on message text.
  Signals: logger, logging, syslog, audit, log_entry

**More to check: Outbound requests between services** (subagent_type: `general`)
- **Credential bound to the destination**: Outbound clients that attach an authorization header, cookie, client certificate, proxy credential, or request signature: on every redirect, retry, and re-parse, the credential must be removed or recomputed when scheme, host, or port changes, and a signature must bind the canonical authority.
  Signals: authorization, redirect, proxy, signature, sigv4
- **Derived fetches of renderers and importers**: Server-side renderers, converters, headless browsers, previewers, and importers that parse supplied content: every derived request (stylesheet, image, frame, font, manifest, feed, archive member) must pass the same destination policy as the top-level reference, through request interception or network isolation of the renderer.
  Signals: puppeteer, playwright, headless, wkhtmltopdf, render, pdf
- **Stored delivery destinations**: Stored webhook, callback, and notification destinations: the worker must apply destination policy to the effective address at each delivery, retry, and replay, not only at registration. Update, disablement, deletion, and tenant transfer must invalidate queued jobs. The host that passed ownership verification must be the delivery host.
  Signals: webhook, callback, delivery, retry, destination
- **Address classification, not host text**: Destination allow-lists and deny-lists that compare host strings or patterns: the check must classify the parsed binary address, covering loopback, private, link-local, IPv4-mapped and translated IPv6, zone identifiers, and non-decimal IPv4 forms, and must reject userinfo, repeated encoding, and ambiguous delimiters.
  Signals: ipaddress, ip_address, private, loopback, cidr, ssrf
- **Scheme, handler, port, and socket selection**: Fetch libraries and transfer tools with more than one protocol backend: an explicit scheme allow-list must apply to the first request and to each redirect, unused handlers must be disabled, and request input must not select a port, local socket path, or proxy tunnel target outside a fixed set.
  Signals: scheme, protocol, curl, socket_path, gopher, port
- **Approved address is the connected address**: The line that resolves a hostname for the destination check and the line that connects: every A and AAAA answer must be approved, and the connection must use the approved address or repeat the check at connect time, including through proxies, retries, and pooled connections.
  Signals: dns, lookup, getaddrinfo, connect, rebind, resolve

**More to check: Protocols and messaging** (subagent_type: `general`)
- **TLS negotiation and endpoint identity**: TLS setup code and configuration for every client and listener: verifier callbacks, hostname checks, minimum version, cipher lists, opportunistic-upgrade handlers, resumption caches. Chain and name validation must be on, a minimum version enforced, the upgrade mandatory with buffered plaintext discarded, and resumed sessions bound to the validated identity.
  Signals: tls, ssl, starttls, hostname, cipher, resumption
- **Resolved names as trust decisions**: Every resolved name or address used in a trust decision: reverse-lookup allowlists, check-then-connect sequences, pooled or reconnecting clients. The connection must use the exact address that was checked, each reconnect must re-apply destination policy, and peer identity must never rest on a name lookup.
  Signals: reverse_dns, gethostbyaddr, ptr, reconnect, lookup

**More to check: Sandboxes and untrusted code** (subagent_type: `general`)
- **Restricted interpreter object graph**: Every object, callback, error value, and module loader that a host passes into a restricted script realm: none may lead to host constructors, prototypes, reflection, or native bindings; modules must resolve from an explicit map; and an OS-level boundary must confine the interpreter process itself.
  Signals: vm, sandbox, realm, isolate, quickjs

**More to check: Smart contracts and consensus** (subagent_type: `general`)
- **Signed-digest domain binding and signer counting**: Every digest that a signature verifier rebuilds: it must bind chain, verifying contract, action, signer-scoped nonce, and expiry in an unambiguous encoding; the nonce must be consumed atomically; malleable signature forms must be rejected; threshold checks must count each validated, current signer once.
  Signals: ecrecover, eip712, nonce, permit, signature, threshold
- **Rounding direction and ledger conservation**: Share, fee, reward, and exchange-rate code: it must multiply before dividing, convert decimal scales explicitly, round against the caller on entry and exit, credit the measured balance change and not the requested amount, and price shares from internally tracked totals that direct donations cannot move.
  Signals: shares, decimals, round, total_assets, mul_div
- **Contract caller checks and initializer closure**: Each state-changing contract function, fallback, batch path, and module hook: authorization must check the immediate caller, never the transaction originator, before any mutation; initializers must run atomically with deployment, be disabled on implementation contracts, and sit behind a monotonic version guard.
  Signals: only_owner, onlyowner, initializer, upgradeable, payable
- **Commit before external call; check call result**: Every external call, value transfer, and token hook in contract code: state must be committed before the call, or one lock must cover every entry point and pricing view that shares the state; every call result must be checked, and a failure must revert the dependent accounting.
  Signals: reentran, non_reentrant, safe_transfer, external_call
- **Participant-movable price, power, entropy, and order**: Inputs to a value-bearing decision that a participant can move within one transaction or block: prices need freshness, round-completeness, decimal, and deviation checks; voting power needs an earlier snapshot; entropy must not come from block fields; swaps and claims need a caller-set minimum outcome and deadline.
  Signals: oracle, price, twap, slippage, deadline, votes
- **Upgrade layout, delegated target, and address code identity**: Proxy upgrades, delegated-execution targets, and trusted addresses: a target must come from a fixed authorized set and never from input; a new implementation must keep storage slot order and namespaces; trust in a predicted or deployed address must bind deployer, salt, and code hash, not code size.
  Signals: delegatecall, implementation, create2, extcodesize, storage_slot, proxy

## Detail Files

- [ATTACK-CLASSES.md](ATTACK-CLASSES.md) — the main file: ordinary classes, terse `More to check` rules with `Signals:` lines, Wildcard and Obvious things condensed. Open with `muse.read` first; come here for full bullet wording.
- [ATTACK-CLASSES-MORE-TO-CHECK.md](ATTACK-CLASSES-MORE-TO-CHECK.md) — full wording of the first `More to check` groups: API styles through Firmware and devices. Open with `muse.read` for those groups.
- [ATTACK-CLASSES-EXTENDED.md](ATTACK-CLASSES-EXTENDED.md) — full Absent and uneven controls, Wildcard, and Obvious things. Open with `muse.read` when assigning one of those classes.
