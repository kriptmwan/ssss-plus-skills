---
name: find-security-vulnerabilities-in-code
description: "Static code audit for in-scope repos: invariant-first, source-to-sink, authz/accounting, diff vs audits, local PoC in real runtime. No Docker/Strix CLI, no linter-warning reports. Subordinate to official scope, SSS+, SOUL multi-chain gate, bug-bounty-playbook. Solidity under $500 still gas; privileged-role/dust/guardrail findings killed."
---

# Find Security Vulnerabilities in Code

## Gate first
Repo + in-scope files + trusted roles + known issues/audit diff.
No scope = no audit claim. Linter/static warnings are leads only,
never findings. No Docker/Strix CLI unless user asks.

## Method
1. **Invariants**: 3-5 fund/data integrity invariants before bug
   hunting (balances vs accounting, authz per object/tenant,
   state transition order, replay/nonce, rounding net impact).
2. **Source->sink**: user input to SQL/command/template/deserialize/
   file/SSRF/auth decision; check sanitizer actually on that path,
   framework defaults, config in typical deployment.
3. **Cross-function**: A->B->A state mismatch, stale cache/allowlist,
   callback/reentrancy, race between check and use, upgrade/fork diff.
4. **History**: prior audits/commits/PRs, known-issue register,
   duplicate check before drafting.
5. **Prove in real runtime**: Foundry fork (EVM), LiteSVM (Solana),
   regtest (BTC), local test harness (web) as fresh unprivileged
   actor. No prank to privileged, no modifying target, net profit/
   impact after fees/gas. Python/TS model alone is not proof.
6. **Kill**: needs owner/admin/operator, dust rounding, deploy
   misconfig vs safe scripts, soft guardrail, self-loss only,
   intended design per README/tests/comments, duplicate.

## Output
Candidate: file/function, invariant broken, prerequisites, PoC
result, cost vs net impact, 3 adversarial kill arguments, minimal
patch, score, LANJUT/SKIP. No candidate = NO_FINDING + areas
checked (static-only areas labelled INCOMPLETE_STATIC).
