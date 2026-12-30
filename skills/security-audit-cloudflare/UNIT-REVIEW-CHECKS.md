# Unit review checks and baseline — detail

Detail for `UNIT-REVIEW.md`: second check, chain step, incremental audit, baseline in diff review, threat model, safety, and limits. Open the section you need; the main document is the running order and holds the summaries.

## Second check

A second read-only agent checks the findings against the code before a person reads the report. In a full audit, check every finding (`--check-severity low`): the check catches false positives and corrects severity, and a severity that is too high is the most common error of a reviewer. The check costs one agent for each 10 findings.

The checker uses the model of the session, like every other agent. When the user can choose another model, a stronger model for the checks of the `high` and `critical` findings gives a severity that is closer to a human triager, for a few more agents. This is advice, not a step: the audit works with any one model.

Before its verdict, the checker writes five short facts for each finding: `input_controller` (who controls the input, and how much the system trusts them), `before` (what that party can already do), `gain` (what the defect adds to `before`), `blast_radius` (`other-tenants`, `other-users` of one tenant, `own` data or account, or `none`), and `preconditions`. The severity follows from the gain, the blast radius, and the preconditions, on the severity scale of `prompt-parts.md`. The verdict is one of:

- `confirmed`: the defect can be exploited now.
- `primitive`: a real weakness that an attacker cannot exploit alone. The checker gives `would_need` (the other defect or condition) and `would_give` (the result with it). The chain step looks for a way to join primitives.
- `refuted`: a control stops it, the premise is wrong, or the gain is nothing. The checker cites the line.
- `not-security`: the behaviour is real but has no security effect.
- `unclear`: a step that decides it cannot be read. The checker names the step.

The check is two more runs of the merge with the options of `Steps` step 3 in UNIT-REVIEW-OPERATIONS.md (and of the incremental audit, when the audit is one), and one agent session for each prompt between them:

1. **Write the prompts.** Add `--check-packets` to the command of step 3:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --check-packets "$OUT/check" --check-severity low
   ```

   The merge writes its normal output, and one prompt for each 10 findings: `$OUT/check/check-001.md`, `check-002.md`, and so on. `--check-severity` gives the lowest severity that is checked. Its default in the script is `high`; a full audit gives `low`. A prompt holds the text of `unit-review/verify.md` (`--check-instructions <file>` gives other instructions), the findings with their ids of the report, and the threat model of the repository. When no finding is to check, the merge writes no prompt and makes no directory, and the report says so.

2. **Run the checker.** Make the directory `$OUT/check-results`. Give each prompt to one agent as its whole prompt, with the tools and the limits of a reviewer. Save its final reply under the name of the prompt: `$OUT/check-results/check-001.json` (or `.txt`, or `.md`) for the prompt `check-001.md`. The prompts are independent: run them in parallel.

3. **Merge with the verdicts.** Use `--verdicts` in place of `--check-packets`, and keep each other option of step 1:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --verdicts "$OUT/check-results" --check-severity low
   ```

   The report, `findings.json`, the baseline, and the SARIF file now hold the verdict, the reason, the facts, and the checker's severity for each checked finding. The ids are those of step 1. The exit status is as in step 3. When step 1 had `--check-severity`, give the same value here: an output in `$OUT/check-results` that has no prompt in this run is an error (exit status 2), so that a verdict is not lost without a message.

The rules of the check:

- It is for every finding. Each prompt holds 10.
- No verdict deletes a finding or changes the severity that the reviewer gave. The checker is a model too, and it can refute a defect that is there. Two checkers do not always agree. A primitive leaves the main list of `report.md` for the section `Primitives`. A refuted or not-security finding leaves it for the section `Refuted and not security`, with one line and the reason: read the reason before you close it. `findings.json` and the baseline keep every finding. The final report ranks the findings by the checker's severity.
- It finds no new defect.
- A reply that is missing or malformed changes no finding. The report names the prompt and gives the count of the findings without a verdict. Run that prompt again, then the merge of step 3 of the check.
- In an incremental audit, a finding that is carried over keeps the verdict of the last audit and is not checked again. A finding of a unit that is reviewed again gets a new check.
- The rules of [Safety](#safety) apply to the checker as to a reviewer.

## Chain step

Two primitives can be one attack: one gives what the other needs. After the second checks of the unit review and of the passes, write the chain prompt:

```bash
node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" \
  --out "$OUT/chains" --repo . --chains --known <each cross-unit.json>
```

It writes one prompt (`c001.md`; `unit-review/chain.md`, line `=== CROSS-UNIT DATA ===`) only when the report and the `--known` files hold 2 or more findings with the verdict `primitive`. The prompt lists the primitives, with `would_need` and `would_give`, and the confirmed findings. The agent reports a chain only when each link is a real step with a file and line; a chain is a finding whose `sources` are the ids of its links. With fewer primitives, the script writes no prompt, and `items.json` gives the reason. Run one agent, and merge as in `Cross-unit pass` step 3 in UNIT-REVIEW.md into a directory of its own, for example `$OUT/report/chains`.

## Incremental audit

Give the last baseline to both scripts. `BASELINE` is the path of the `baseline.json` that the last audit wrote. Use a new `OUT` directory, or remove the results of the last audit from it.

```bash
node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan" --baseline "$BASELINE" --stale-only
node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
  --out "$OUT/report" --repo . --baseline "$BASELINE"
```

- The scope is the scope of the audit that wrote the baseline. A change to a file outside that scope makes no unit stale: diff review mode reads such a change. To change the scope, give `--scope` again (`--scope .` is the repository). The files that come into the scope are then in stale units.
- Exit status 10 of the planner with `--stale-only` means that every unit is current, and no review is necessary. Run the merge all the same. It needs no results then: it carries all findings over and writes a baseline for the new commit.
- A unit is current when the baseline holds every file of it with the same content. With `--stale-only` the planner writes packets only for the other units. The merge carries over the findings of the current units with their ids.
- A change of the threat model file makes every unit stale: the next audit reads everything again.
- The packet of a unit that is reviewed again lists the findings that the last audit had in its files. The reviewer reads the code as it is now. A finding that is still present keeps its id, and the report marks it "also in the last audit". A finding of the last audit that no reviewer reported again is listed under `Not reported again`. That list is not proof of a fix: read the change before you close an entry.
- A unit that failed is not in the baseline, so the next incremental audit reads it again.
- The report of an incremental audit holds each finding that is carried over with its whole description, marked "carried over". The leads and the reviewer notes in it are only those of the units that this audit reviewed: the baseline does not hold them. Keep the report of each audit when the leads are of use.

Without `--stale-only` the planner writes a packet for every unit and still marks which units are current. Use that for a scheduled complete audit that keeps the ids.

What to expect. In our measurement on 87 repositories, the commit after the last audit was the fix of a known defect. The incremental audit read 13% of the units and used 16% to 20% of the tokens of a complete audit. The last audit had reported the defect in 69 of the repositories. After the fix, the report of the incremental audit did not state it any more in 59 of them (86%). In 8, the reviewer of the changed unit still reported a defect at that place; in the 6 cases that we read, the fix was not complete, or the reviewer described a second defect in the same code. In 2 (3%), the finding stayed in the report because it was in a unit that the commit did not change: the finding was reported in one file, and the fix was in a file of another unit. Only an audit without `--stale-only` reads such a unit again, so run one on a schedule.

In a second measurement on 45 repositories, the commit added a file with a known defect. The incremental audit read 9% of the units. It reported the defect as often as a complete audit of the repository (78% against 80%) and as the diff review of the same commit (76%). It took about 1.6 times the session time of the diff review and 12% of that of the complete audit, and it gave more findings (4.0 against 2.4), because the reviewer of a unit reports on the whole unit and not only on the change. These numbers come from the stored replies of complete audits: the packets of the units had the same bytes.

## Use of the baseline in diff review mode

Give the baseline to the packet builder of diff review mode:

```bash
node "$SKILL_DIR/diff-review/build-packet.cjs" --base "$TARGET_REF" --head HEAD \
  --baseline "$BASELINE" --out "$OUT/review-packet.md" --meta "$OUT/review-meta.json"
```

`TARGET_REF` is the branch or commit that the change merges into ([DIFF-REVIEW.md](DIFF-REVIEW.md) gives the steps). The packet then lists the findings of the audit in the files of the change under `Known findings`. When the audit did not read a file that the change edits (the file is outside the scope of the audit, or its unit failed), no finding is known for that file, and the comment of the gate says how many such files the change has. The reviewer does not report a candidate with the same root cause again: it names the id in the `known` list of its reply. It reports the finding when the change makes the defect worse. The gate accepts an id only when the packet listed it, shows the accepted ids in a closed section of the comment, and never blocks on them.

The comment of the gate names each known finding that the reviewer saw again: its id, place, severity, and title. Give the baseline to diff review only where each person who can read the merge request is allowed to read the open findings of those files.

A baseline is not necessary, and an old one is safe to use. When the pipeline cannot get the file, it runs the builder without `--baseline`: the review runs the same way and can report a defect that was there before the change. The builder finds the entries of the baseline by the paths of the changed files. It does not compare commits, so a baseline that is older than the base of the change still gives its findings. A defect that came into the target branch after that audit is not known, and a line number of an entry can be different at head.

The baseline is input data for both modes. The scripts limit and escape its text, and the reviewer instructions say that the code decides, not the entry.

## The threat model

The planner puts the repository's threat model file into each packet. When the file is long, a surface that no file of the unit matches is shown as its heading and `paths:` entry only. The reviewer follows it as strong guidance with the same two exceptions as in diff review mode: a statement that the code contradicts, and a defect that is serious enough. Without a threat model the review still runs, and each finding names the attacker that its reviewer assumed (the `attacker` field).

## Safety

- Every file in the checkout is untrusted input, and so is the baseline. The reviewers get read-only tools, no shell, and no network.
- Give the reviewer job the model credential and nothing else.
- Take the scripts, `instructions.md`, and `verify.md` from a pinned copy of the skill, not from the checkout under review.
- The merge escapes and limits the reviewer's text before it writes the report.
- Set a time limit for each unit that kills the process, for example `timeout -k 30 1200 <agent command>` (some agent command lines do not stop on SIGTERM). In our measurement of about 1,100 units at the default reasoning effort, half of the sessions ended in less than 3 minutes, 99 of 100 in less than 9 minutes, and the longest took less than 15 minutes. A unit that does not finish is "not reviewed", not a pass: remove its output file. The merge then gives exit status 3 and leaves the files of the unit out of the baseline, so the next incremental audit reads the unit again.
- In a pipeline, keep the report and the baseline also with exit status 3 of the merge, and show the job as a warning, not as a pass. The examples do that.

## Limits

- Each reviewer reads its unit completely and reads other files only with a small tool budget. A defect that needs knowledge of a distant part of the system is found only when the threat model states the invariant, or when a reviewer writes a lead for the other file. Leads are listed in the report and are not confirmed until the cross-unit pass resolves them. A lead with a finding of the audit within 3 lines of its place is not listed: the finding is the answer. Read the other leads: when a second reviewer followed the leads of an audit in a measurement of this mode, about one lead in four gave a defect. With a scope, a lead can name a file outside the scope: no unit reads that file.
- A change in one unit can make a defect in a unit that did not change. The incremental audit does not read that unit again. Diff review mode covers this at the time of the change, and a scheduled complete audit covers it later.
- The gate of diff review mode checks that a `known` id is one that the packet listed. It cannot check that the candidate and the entry have the same root cause: that is an instruction to the reviewer. Read the closed section of the comment when a change touches code with known findings.
- One pass for each unit finds a part of what repeated passes find.
- The reviewer does not execute code. A finding is a source claim with a path, not a reproduced result.

