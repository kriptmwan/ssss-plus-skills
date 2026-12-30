---
name: vivek-asset-first-bounty
description: "Asset-first bug bounty workflow adapted from Vivek (0xvivekd) via B612 Security story (21 Dec 2026): pick fewer, bigger/older proven-payout programs, grind ONE highest-value asset with an open-ended find-all-bugs goal for 4-5 rounds, convert one lead at a time, PoC-or-nothing, no mocks, whole-protocol interaction, git-history diff for intended design. Use for smart-contract (EVM/Solana/Cosmos) and Web2/API hunts when depth on one asset beats breadth. Subordinate to SSS+ Elite gate, official program scope, and draft-only submit approval."
sources: https://b612security.com/stories/0xvivekd
---

# Vivek Asset-First Bounty Workflow

Adapted 21 Dec 2026 from B612 Security, "The AI Workflow Behind a
$1,000,000 Bug (w/ Vivek)" — paraphrased method, not copied text.
Dedupe check that day: no existing skill covered asset-first +
multi-round goal grinding + history-diff triage; `bug-hunter` is
precision/single-pass code audit, `bb-methodology` is a 5-phase
orchestrator. This skill is the depth loop that sits inside them.

## Authority order (non-negotiable)

1. Official program scope/rules + SSS+ Elite gate win over this skill.
2. Anti-duplicate first: MEMORY rejected/NO_FINDING log, known issues,
   disclosed reports, prior findings on the same asset.
3. Draft-only: a verified finding stops at draft until the user gases
   that exact submit. Speed never overrides scope.
4. Payout gate unchanged: proven payout, big reward, free/self-hosted
   first; sulit/bayar/ribet = skip and record.

## 1. Pick the program (fewer, deeper)

- Prefer bigger, older, well-funded programs with proven payouts over
  fresh saturated ones; duplicates pile up on small/new scopes.
- Use reputation/funding/codebase-purpose knowledge to shortlist, then
  verify live: scope, reward table, payout proof, eligibility, KYC,
  submission channel actually works.
- Commit to ONE program at a time. Depth and staying power beat
  spraying many targets shallowly.

## 2. Pick ONE asset, not an impact

- Do not start from a bug class or impact and work backwards.
- Choose the single asset with the most money at risk OR the largest
  attack surface (contract, module, service, endpoint group).
- Paste the program rules into the working context first, then run an
  open-ended goal on that asset only: "find all bugs in <asset>".
- No checklist seeding: do not hint bug classes up front; let the
  pass surface what it surfaces. Checklists come later, if at all.
- Grind, don't one-shot: keep the goal running past the first clean
  or shallow pass (see rounds below).

## 3. Rounds and walk-away rule

- A clean round is not a verdict. Repeat the asset pass 4-5 rounds,
  varying angle/model/prompt each round, before judging the asset dry.
- Complex findings may need 10+ rounds over several days; budget for
  that on high-value assets instead of switching early.
- Walk away only after the rounds are spent with no live lead, or the
  payout/scope gate fails. Record NO_FINDING/INCOMPLETE honestly —
  never dress INCOMPLETE/BLOCKED up as NO_FINDING.
- Track rounds in hunt notes: asset, round #, angle tried, leads,
  verdicts. This is the anti-repeat ledger for the next session.

## 4. Convert leads one at a time

- Every pass returns leads, not findings. Drill into ONE lead at a
  time with follow-up questions; never chase several at once.
- If stuck, ask the model itself: "what would you do in this case to
  find a bug?" — then verify its answer like any other lead.
- Valid + proven -> draft report immediately (submit per approval
  rule). Invalid -> kill it plainly, log why, repeat the loop.

## 5. False-positive filters (the four constraints)

Apply all four before a lead may be called a finding:

1. **PoC or nothing.** No reproducible proof, no report. Runtime proof
   in the real environment (Foundry fork / LiteSVM / regtest / own
   test accounts), fresh EOA/no privileged role, net profit or
   permanent lock after fees/gas/slippage where money is claimed.
2. **No mocks.** PoC must hit the real target code/state, not a
   mocked stand-in that assumes the bug.
3. **No isolation.** Never judge a function alone; trace its
   interaction across the whole protocol (A -> B -> A state flows,
   accounting vs real balances, cross-contract/cross-service calls).
4. **History check.** Read git history/changelog around the suspect
   code: known issue, intended design, or a recent change that
   introduced the flaw? The $1M-class bugs hide in "it was safe, then
   they changed it". A lead that history shows as intended design
   dies here, however clever it looks.

Plus the standing kill-switches: privileged-role requirement,
rounding dust without net impact, deploy misconfig, plain revert,
soft-guardrail complaints — discard immediately.

## 6. Triage judgment stays human-shaped

- Intended-design calls are where models are weakest; spend the
  deepest scrutiny there (README, @dev comments, tests, history,
  disclosed reports).
- Write the 3 strongest downgrade arguments (Invalid / Duplicate /
  Informational) before drafting. If one still stands, discard.
- One report = one bug, unless a chain is the bug and is proven
  end-to-end.

## 7. Experiment loop

- The workflow itself is a variable: try new open-source skills,
  prompts, and models as they appear; keep what measurably cuts
  false positives or finds real leads, drop the rest.
- Measure per program: rounds run, leads, confirmed, duplicates,
  false-positive rate. Tune from those numbers, not vibes.

## Output per hunt

- Hunt notes: program gate verdict, chosen asset + why, round ledger,
  leads killed with reasons, history-check results.
- Draft report only for PoC-proven findings, with reproduction a
  triager can follow step by step.
- NO_FINDING summary (3 lines: areas covered) when rounds are spent
  clean — that is a success outcome, not a failure to hide.
