# Attack Classes — Extended (full text)

Full wording of three blocks condensed in [ATTACK-CLASSES.md](ATTACK-CLASSES.md): Absent and uneven controls (an ordinary class every reviewer applies), Wildcard, and Obvious things. Open this file when assigning one of these classes to a hunter or when the condensed bullets leave a case undecided.

**Absent and uneven controls** (subagent_type: `general`)
The other classes start from code that is present: a sink, a check, a primitive. This class starts from a control that must be present and is not, or that one path applies and another path does not. No line of such code looks wrong, so a reader can read the whole file and report nothing. Before you read an implementation, write down the controls that the entry point or the option must have. Then find the line that applies each one:
- **Sibling comparison**: List the handlers, methods, message types, or wrappers that do the same kind of work. Compare the checks of each: authentication, authorization, validation, sanitizing or wrapping, size limit, attempt limit. Does one sibling have fewer checks than the others? Was a method or a type added after the control was written and never brought under it?
- **One option, every path**: For each option that exists for security (proxy, name resolution, TLS settings, host allow-list, redirect limit, timeout, strict or sandbox mode), list every transport, protocol version, redirect, retry, fallback, and fast path. Does the option reach each one? Does it survive a copy, merge, clone, or serialization of the options object, including the values that a serializer drops (functions, class instances, unknown keys)?
- **Every path to the same effect**: List every way to reach a protected effect: each hostname and alias, default platform name, preview or version URL, port, protocol, API version, rewrite target, internal call, and direct origin. Does each path pass the same authentication, policy, and limits, evaluated on the request that the code finally receives?
- **State that outlives its request**: Module variables, singletons, caches, pooled connections with their session settings, async context, warm workers. Can the identity, headers, or tenant data of one request stay there and reach the next? Identity set for one request must be cleared on every exit, including errors. A handler that runs without a request (timer, scheduled job, queue consumer, socket event): where does it get its principal?
- **Limits on work before authentication**: What bounds the failed attempts at a login, token, code, or reset check? What bounds the size of a body, message, or frame, the number of items, and the nesting depth before the caller is known? State the secret or the resource that the absent bound protects.
- **Values from the peer against local state**: Identifiers, indexes, lengths, sequence numbers, and state names that the other side sends. Is each one checked against what this side created, owns, or expects in its current state? A client that reads from a server needs these checks as much as a server that reads from a client.
- **Names that reach an interpreter**: A sort column, field name, table, operator, direction, header name, or format that the request chooses. Value escaping does not protect a name. Is the name checked against the set of registered names before it goes into a query, path, template, or command?
- **Setup and first-run paths**: Does an installer, first-user, or bootstrap endpoint decide "not set up yet" and then act in a separate step? Can two requests both pass the decision? Is the endpoint closed after setup on every route that reaches it?
- **Helpers written for trusted input**: A parser, expander, loader, or merge function made for operator input (command line, local configuration, environment) often has convenience features: expansion from the process environment, file inclusion, interpolation, wildcard match. Is the same helper called on data from a package, image, manifest, repository, request, or peer? Name the convenience feature that the untrusted side then controls.
- **Authority given to a callee**: What does a child process, plugin, hook, template, or sandboxed code get from its parent: environment, open descriptors, credentials, working directory, globals? Compare what it gets with what it needs.
- **Check and use on the same form**: Is a value compared, matched, or validated in one form (raw, encoded, mixed case, not normalized) and used in another? Does the output of the serializer parse back to the same structure? Cite both lines: the check, and the later decode, normalize, resolve, or serialize step. When two components decide on the same bytes (an inspector and a parser, a signer and a resolver, a policy matcher and a router, a cache and an application), do they agree on duplicates, encodings, case, Unicode form, delimiters, and empty or trailing parts? Content above an inspection limit, or content that does not parse, must be blocked, not passed.
- **Indirect reach of a filtered property**: A filter or sanitizer examines one element, key, or node at a time. Can another element set, target, alias, or reference the filtered property (animation or binding targets, references, includes, prototypes, redirects)?
- **Failure paths**: When a check raises an error, times out, gets an absent or empty value, or loses its backing store (cache, database, remote service), does the code deny? Find each `catch`, default value, and early return on a security decision, and what the caller gets.

An absent control is a finding only with a concrete boundary: name the caller who reaches the path, the control that is absent, the sibling or path that has it when one exists, and the result. Do not report an absent second layer when a control at a cited line gives the same guarantee.

**Wildcard** (subagent_type: `general`)
You are not given a category. Find vulnerabilities outside the standard classes already assigned.

Read code that looks boring or disconnected from security. Follow incomplete, experimental, compatibility, and fallback features, but retain the same concrete boundary and validation requirements as every other class.

Use these starting points, but do not limit yourself to them:
- What is the strangest code in the codebase? Why does it exist? What happens if it is abused?
- Are there any features that feel half-finished, experimental, or bolted on? Those have the weakest security because they got the least review.
- What happens if you use the API in a way the frontend never would? The UI constrains users, but the API does not. What API calls are possible but never made by the client?
- Are there any hidden or undocumented endpoints, parameters, headers, or features? Look at route registrations, middleware, and config for things that are not in the docs.
- What happens when you mix features that were not designed to work together? Localization + preview + caching. Import + plugins + webhooks. OAuth + impersonation + API keys.
- Is there anything interesting in the git history? Reverted security fixes, commented-out auth checks, secrets that were committed then removed (still in history).
- Which valid-account actions affect other users, shared integrity, availability, or operator-owned cost? Verify containment, quotas, authorization, and recovery around those actions.
- Which operations are irreversible or require elevated confirmation? Bind authorization and approval to the final principal, action, and resource.
- What assumptions does the code make about the environment? That the database is local, that the clock is accurate, that DNS is trustworthy, that the filesystem is case-sensitive?
- Look at the test files — what are they **not** testing? Compare the edge cases the developer thought about (tests exist) with the ones they did not (no tests).

Pursue anomalies inside your assigned scope until the invariant is settled. If something looks strange, read it until you can state whether it is safe. If a function has a comment explaining why it is safe, verify the explanation. If a variable is named `temp` or `hack` or `legacy`, read it closely.

**Obvious things** (subagent_type: `general`)
Other agents hunt subtle bugs. This agent checks the basic exposures that are easy to overlook because everyone assumes someone else already checked them:
- Are there any hardcoded passwords, API keys, tokens, or secrets in the source? (grep for `password`, `secret`, `apikey`, `token`, `Bearer`, `-----BEGIN`, common default passwords)
- Are there any TODO/FIXME/HACK/XXX comments that reference security? (`TODO: add auth`, `FIXME: validate input`, `HACK: skip permission check`)
- Is debug mode / dev mode properly gated? Can it be enabled in production via environment variable, query parameter, or header?
- Are there test/example/seed credentials that work in production?
- Is there a `/debug`, `/admin`, `/test`, `/status`, `/health`, `/metrics`, `/env`, `/.env`, `/config` endpoint that is unprotected?
- Are there any `.env`, `.env.local`, `credentials.json`, `*.pem`, `*.key` files checked into the repo?
- Does the `.gitignore` actually cover secrets, uploads, and local config?
- Are dependencies pinned? Are there known CVEs in the dependency tree? (check lockfiles)
- Are there any `eval()`, `exec()`, `child_process`, `Function()`, `vm.runInContext`, `import()` with dynamic input?
- Are CORS headers set to `*` or overly permissive? Is `Access-Control-Allow-Credentials` combined with a wildcard origin?
- Are cookies missing `HttpOnly`, `Secure`, or `SameSite` attributes?
- Are there any open redirects? (parameters named `redirect`, `return`, `next`, `url`, `goto`, `continue` that feed into redirects without validation)
- Is TLS enforced? Are there any HTTP-only endpoints?
- Are error responses in production returning stack traces, internal paths, or SQL errors?

This agent does not need to be creative. It needs to be thorough and literal. Check every item. Report each result.

**Important**: For any finding this agent reports, it must verify the full code path, not just surface appearance. If a cookie is missing `HttpOnly`, check whether the cookie contains security-sensitive data and whether JS needs to read it by design. If an error message contains a field name, check whether the field is ever actually populated with sensitive data. A flag is not a finding — trace the impact before reporting.

## Detail Files

- [ATTACK-CLASSES.md](ATTACK-CLASSES.md) — the main file: ordinary classes, terse `More to check` rules with `Signals:` lines, and these three blocks condensed. Open with `muse.read` first; come here for full wording.
- [ATTACK-CLASSES-MORE-TO-CHECK.md](ATTACK-CLASSES-MORE-TO-CHECK.md) — full wording of the first 37 `More to check` bullets (API styles through Firmware and devices). Open with `muse.read` when a terse rule leaves a case undecided.
- [ATTACK-CLASSES-MORE-TO-CHECK-2.md](ATTACK-CLASSES-MORE-TO-CHECK-2.md) — full wording of the last 27 `More to check` bullets (Interpreters and injection through Smart contracts). Open with `muse.read` for those groups.
