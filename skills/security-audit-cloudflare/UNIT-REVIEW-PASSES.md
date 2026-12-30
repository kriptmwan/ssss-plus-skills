# Unit review passes — detail

Detail for the passes named in `UNIT-REVIEW.md`. Open the section for the pass you are about to run; the main document gives the order, the summaries, and the second-check rule for every pass. Section names without a file are in `UNIT-REVIEW.md`.

## Cross-unit pass

Each unit reviewer reads its unit and a few other files. It misses a defect that needs two units to see: a state that one flow ends and another flow still uses, a check that one flow makes and a sibling flow omits, a key that one unit builds from a field that is empty for some callers. It also leaves questions: leads for other files, `open` conditions (a candidate that one fact outside its reading decides), findings with an inferred step, and candidates that it dropped in its notes. The cross-unit pass gives all of that to a few agents that can read the whole repository. Each agent resolves the items of its prompt, groups the findings that have one root cause, and follows state and decisions across units.

Do it after the merge (`Steps` step 3) and the second check:

1. **Write the prompts.**

   ```bash
   node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" \
     --out "$OUT/cross-unit" --repo .
   ```

   One prompt holds the index of all findings, the list of units, and about 40 of the items in full, in the order of their paths: `$OUT/cross-unit/x001.md`, and so on. `--context <dir>` (more than one time) names another repository that the agents may read, for example the service that issues the tokens that this code trusts. Give a context repository only when the user names it or approves it. Without one, an agent marks a fact in another repository `unresolved` and names it.

2. **Run the agents.** One read-only agent for each prompt, with the prompt of `In an agent session` step 2 in UNIT-REVIEW.md and `=== CROSS-UNIT DATA ===` as the line. The agent needs read access to the context repositories too (`--read` of `delegate/run-agents.cjs`). Save each reply in `$OUT/cross-unit-replies/` under the name of the prompt.

3. **Merge.**

   ```bash
   node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --packets "$OUT/cross-unit" \
     --replies "$OUT/cross-unit-replies" --out "$OUT/report" --repo .
   ```

   When the dependency check ran, add `--deps "$OUT/deps/deps.json"`: the merge then names the locked packages that the unresolved items name (see `Second round`).

   The output is `cross-unit.json` and `cross-unit.md` beside the report. A new finding has an id that starts with `X-`. Each item gets `defect`, `no-defect` (with the line that decides), `unresolved` (with the fact that decides and where to read it), or `not answered`. Exit status 3: a prompt has no usable reply; run its agent again and merge again.

**Second round.** Most `unresolved` items name a fact in another repository, in a dependency that is not installed, or in a deployed setting. When the user names or approves a directory that holds it (a context repository, or the source of a dependency; see below), run step 1 again (with `--plan`) and add `--unresolved "$OUT/report/cross-unit.json" --context <dir> --max-items 10 --out "$OUT/cross-unit-r2"`. The prompts then hold only the unresolved items, each with the fact that the first round named. Run the agents with `--read <dir>`, and merge into another directory, for example `$OUT/report/r2`.

The source of a dependency is optional for round 2. A package can be large, and an agent spends its budget to read it. So fetch only the packages that decide an item on a critical route: an entry point that authenticates or authorizes a caller, or that reads or writes the data of another principal. The merge of round 1 with `--deps` (or `cross-unit.cjs --report ... --unresolved "$OUT/report/cross-unit.json" --dep-sources "$OUT/deps/deps.json" --out "$OUT/dep-sources"`) does the selection with no model and no network:

- It matches the text of each unresolved item (`decides`, `claim`, `reason`) against the locked packages of `deps.json`: exact names, scoped names (`@scope/pkg`), Go module paths (also as the start of a package path), Maven `group:artifact`, `name@version`, and names after `node_modules/`. A name with no scope and no separator (`-`, `_`, `.`, `/`, `:`) can be an English word (`jose`, `bindings`, `signature`): it counts only where the text writes it as a package: in code quotes, with a version, after `node_modules/`, in an import, require, or `use name::` path, on a manifest line (`name==1.2`, `name = "1.2"`), or next to a word such as `package`, `library`, `module`, or `SDK`.
- It recommends at most 5 public packages that an item on a critical route names, and gives for each the items that it would decide and the size of its archive (`size unknown` until the size command ran).
- It prints two `deps/scan-deps.cjs` commands: one with `--sizes` that asks the registry for the sizes (for npm the unpacked size of the version metadata, else the archive length) and downloads nothing, and one with `--fetch-sources <dir> --fetch-package <name>` that unpacks the registry archives (no install script). Ask the user to approve the fetch, with the sizes, before you run it. Each command writes to its own `--out` directory, so `deps/deps.json` keeps its advisories. Run `--dep-sources` again with the `deps.json` of the size command to see the sizes in the list.

A package that the user does not approve stays unresolved: its items go to the owners.

**Lifecycle pass.** A state that one flow ends and another flow still accepts, a check that one path makes and another path to the same result does not, and a state made for one context that completes a flow for another: these need every flow on one state, and the agents of step 2 spend most of their budget on their items. The lifecycle pass gives each state family its own agent:

1. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/lifecycle-map" --repo . --lifecycle-inventory` writes one prompt, `l000.md` (`unit-review/lifecycle-inventory.md`). One agent maps the states that grant something and the flows that create, use, end, and copy them. The line is `=== LIFECYCLE DATA ===`.
2. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/lifecycle" --repo . --lifecycle-states <reply of l000> --known "$OUT/report/cross-unit.json"` (one `--known` for each earlier `cross-unit.json`) writes one prompt for each family (`s001.md`, `s002.md`, ...), up to 25 (`unit-review/lifecycle-flow.md`). Each prompt holds the family and the lifecycle blocks of the attack-class files, copied at each run from `WEB-PROTOCOL-AND-AUTH.md`, `DATA-ISOLATION-AND-LIFECYCLE.md`, and `ATTACK-CLASSES.md` (the list is `LIFECYCLE_CLASSES` in `cross-unit.cjs`; a test fails when a block is renamed). The pass adds no class of its own: it applies those classes to every flow of one state, which a unit reviewer cannot reach. Run one agent for each, with the same line.
3. Merge as in `Cross-unit pass` step 3 above, with `--packets "$OUT/lifecycle"` and an output directory of its own, for example `$OUT/report/lifecycle`.

Read `Unresolved` first after the new findings: each entry names one fact that an owner can check, and some of those facts decide a serious defect. A `no-defect` resolution is the claim of a model: read the line that it cites before you close the item. The pass does not change `findings.json` or the baseline.

**Second check of new findings:** as in UNIT-REVIEW.md, `Second check`; the pass's `cross-unit.md` then lists primitives and refuted/not-security findings in sections of their own.

## Entry-point pass

A unit reviewer compares a handler with the siblings in its own unit. A route that lacks the check of its peers in other units, or a whole group of routes that lack the same check, needs the map of every entry point.

1. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/entry-map" --repo . --entry-inventory` writes one prompt for each 15 units (`e001.md`, ...; `unit-review/entry-inventory.md`). Each agent lists the entry points of its part, their kind, and the controls on each path, each with the line that enforces it. The line is `=== ENTRY DATA ===`.
2. `... --out "$OUT/entry" --entry-groups <directory of the replies> --known <each earlier cross-unit.json>` groups the entry points by kind and marks the outliers: a control that more than half of the peers have and one lacks, a control that a third or fewer have, and a `form` outlier. The script reads only the replies of the directory: `run-agents.json`, `run-agents.log`, and `raw/` of `delegate/run-agents.cjs` are not replies. It writes one prompt for each group with an outlier or a state change, up to 25 (`unit-review/entry-group.md`), with the ordinary attack classes. Run one agent for each, with the same line, and merge as in `Cross-unit pass` step 3 into a directory of its own, with the second check of the new findings.

**One input, two readers.** The inventory also records, for each entry point, the request field that the authorization decision reads (the path, the host, a header, a parameter) and each component on the path that reads the same field, with the form in which it reads it: raw, decoded, cleaned or normalised, case-folded, or the first or last of repeated values. The router and proxy configuration files (a Caddy JSON file or a Caddyfile, nginx, Envoy, an ingress, the route files of an API gateway) are components. An entry point whose authorization reads the field in another form than the router or the upstream reads it is a `form` outlier, in a group of any size: the decision is about one object, and the request reaches another. `advise.cjs` counts the routes of such configuration files, so a gateway whose routes are in configuration gets this pass.


## Variant search

Selection and order as in the main document: `... --out "$OUT/variants" --variants --known <each cross-unit.json>` writes one prompt for each (`unit-review/variant.md`), with the line `=== CROSS-UNIT DATA ===`. The severity of the second check counts when it gives one. The prompts go to the findings of the highest severity first, then of the highest confidence, and there are at most 10 for one repository (`--max-variants`). `--variant-severity high` takes only high and critical findings. An unclear, primitive, refuted, or not-security finding gets no prompt. Run one agent for each prompt, and merge into a directory of its own, with the second check of the new findings.


## Companion sections

Each unit packet holds the ordinary attack classes of `ATTACK-CLASSES.md`, and up to 6 KB of the companion class files (for example `WEB-PROTOCOL-AND-AUTH.md` or `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`). The planner chooses them from the words and the paths of the files of the unit, with no model: at most 2 files, and from each file the core discipline, the 2 attack-class sections whose words the code uses most, and the validation rules. When the text is longer than 6 KB, the section with the lowest score leaves first. The packet says which sections it holds and why, and `plan.json` lists them for each unit (`units[].companions`). The packet also gets the blocks of `More attack classes` of a chosen file, and the `More to check` bullets of `ATTACK-CLASSES.md`, when the code uses at least 2 words of the block: at most 2 from each file, and at most 1.5 KB of the 6 KB for all of them. A unit with no signal gets no companion section. The signals are in the class files: the lines `Signals:` and `Path signals:` under the title of each companion file select the file, the line `Signals:` under the heading of each attack-class section selects the section, and the line `Signals:` under each More block selects the block. `attack-classes.cjs` reads them and says how they match; a packet gets a section without its signal line.

A unit that holds the configuration of a known framework or server (for example `superset_config.py` or a Django `settings.py`) also gets the section of that framework from `FRAMEWORK-DEFAULTS.md`: the security defaults that the reviewer checks where the configuration does not override them. The planner chooses them with no model, within the limits of `FRAMEWORK_LIMITS` in `framework-defaults.cjs`; a section marked `Kind: supplement` (a build tool such as Vite) is added after the frameworks and does not take the place of one. A diff review packet gets the companion and framework sections by the same rules, from the changed files at head. `plan.json` lists them for each unit (`units[].frameworks`). The file holds the frameworks, the `Files:` and `Imports:` lines that detect each, and the defaults; the `Candidate rules` say how to cite a default.

When the repository has `.security-audit/context.md`, or the planner gets `--org-context <file>`, each packet also gets the topics of that file whose `Signals:` words the code of the unit uses, at most 2 KB (SKILL.md, "Use the organisation context file"). `plan.json` names the file and its hash (`org_context`) and the topics of each unit (`units[].org_context`). A new or changed file makes every unit of an incremental audit stale, as a changed threat model does. `cross-unit.cjs` takes the same option, and selects topics by the words of the items of each prompt.


## History lens

A defect that the owners fixed once often has a sibling that the fix did not reach. `... --out "$OUT/history" --repo . --history --known <each cross-unit.json>` reads the git history of the checkout and takes up to 15 commits whose message names a security fix, each with the files that it changed and the first 20 lines of the change. They become history items (`H-`), 5 in each prompt, in up to 3 prompts (`h001.md`, ...; `unit-review/variant.md`, line `=== CROSS-UNIT DATA ===`). Each agent searches for the same root cause in other places, and for a place where the fix is incomplete. Merge into a directory of its own, with the second check of the new findings.

A checkout without history (a snapshot with one commit), or with no such commit, gets no prompt: `items.json` gives the reason, and the final report names the lens as run with nothing to do. A version update of a dependency is not a seed: the dependency check covers it.

## Stated invariants

The documents of a repository often state the security properties that the code must keep: `SECURITY.md`, threat model files, `docs/` and design records, `AGENTS.md` and `CLAUDE.md`, and the security sections of README files. Round 1 of the cross-unit pass (with `--repo`) takes up to 30 such statements (4 KB): sentences with `must`, `never`, `always`, `only`, `invariant`, or `guarantee` that name a security term. Each becomes an item (`I-`) that asks the agent to check that the property holds on every path. The items are divided among the prompts of round 1, so they add no agent. An item that round 1 leaves unresolved goes to round 2 with the others.


## Dependency check

The planner leaves out lockfiles, and a unit reviewer reads code, not versions. So the audit sees a known defect of a dependency only through this check. It has two parts: a script lists the advisories of the locked versions, and the cross-unit pass decides for each one whether this repository reaches it.

1. **Advisories.** `node "$SKILL_DIR/deps/scan-deps.cjs" --repo . --out "$OUT/deps" --advisories --fetch-sources "$OUT/deps/src"`. It reads every lockfile and manifest that git tracks (npm, pnpm, yarn, Bun, Go with the standard library, Cargo, Python, and the others that `--help` lists) and asks OSV for the advisories of the public packages. `--outdated` also lists the direct dependencies behind their latest release: not a finding, but a major version behind can mean that the locked line gets no security fixes. `--fetch-sources` unpacks the registry archive of each affected version, for reading only.

   This is the one step of the audit that sends data out: the names and versions of public packages, to OSV and to the registries. The script never sends a package that an `.npmrc` maps to another registry, a Go module that is not on a public host or is in `GOPRIVATE`, a crate that is not from crates.io, a Python package when the checkout names another index, or a name that `--private` gives. Without `--yes` it prints the count and the hosts and sends nothing: show that to the user, and run it with `--yes` when the user approves.

2. **Reachability.** `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/deps-check" --repo . --advisories "$OUT/deps/deps.json" --context "$OUT/deps/src"`. One prompt holds at most 10 package versions. By default the items are the advisories of production dependencies (not dev dependencies) with a severity of `medium` or above, or with no severity in the database; the script prints how many it left out, and `items.json` records it. With no item, it writes no prompt and no agent runs. `--all-advisories` also takes the advisories of dev dependencies and of low severity. Then run the agents of the prompts (`--read "$OUT/deps/src"`), and merge as in `Cross-unit pass` step 3 into a directory of its own, with the second check of the new findings. An advisory becomes a finding only with a path from input that a less-trusted party controls to the affected code; the others get `no-defect` with the reason, or `unresolved` with the fact. For round 2 of the advisories that stay `unresolved`, write the prompts with the same command and add `--unresolved <cross-unit.json of the reachability merge>`: the prompts hold only those advisory items, with what the first round found.

Without network, or without approval, say in the report that no dependency was checked. A lockfile that the script cannot read (the binary `bun.lockb` of older Bun versions, or a file with no locked version) is named in `deps.md`, and the final report lists it as a gap: `dependency check read no package from <lockfile>`.

## Dependency parsers

A dependency that parses data from an untrusted source can give this repository a defect that no unit reviewer sees: the unit reads the call, not the parser. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/dep-parsers" --repo . --dep-parsers "$OUT/deps/deps.json" --known <each cross-unit.json>` (add `--entry-groups <directory of the inventory replies>` when the entry-point pass ran) writes at most 3 prompts (`p001.md`, ...; `unit-review/dep-parser.md`, line `=== CROSS-UNIT DATA ===`). Each is for one locked public dependency that parses mail and MIME, XML, HTML, YAML, JSON5 or TOML, images, archives, PDF, regular expressions, URLs and paths, or a protocol or token format (the lists are in `deps/parsers.cjs`, one for each ecosystem), and that a file or the text of a finding, lead, open condition, or entry point names. The agent reads the functions of the package that this repository calls, for super-linear time on crafted input, unbounded allocation or recursion, missing limits, and behaviour that this use assumes but the library does not guarantee. A finding is cited at the call in this repository.

The agent reads the source of the package when a `--context` directory holds it (the `--fetch-sources` directory of scan-deps). When it is not there, the script prints the scan-deps commands for the sizes and the fetch: fetching is optional, so ask the user first. Without the source, the agent reads the use, and a fact in the library is `unresolved`. Run one agent for each prompt, and merge into a directory of its own, with the second check of the new findings.


