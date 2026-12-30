---
name: skill-evolution-patterns
description: Patterns from five self-evolving skill frameworks (EvoSkill, AutoSkill, SkillClaw, CoEvoSkills, penguin-harness) for improving local skills from hunt/task outcomes without external API loops.
---

# Skill Evolution Patterns

Distilled 2026-12-13 from five repos (none installed; their loops need paid model API access, and Muse self-improvement already runs in background). Use these patterns manually when a hunt/task fails or repeats.

## Sources

- EvoSkill (sentient-agi, Apache 2.0): discovers skills from failed trajectories; mutate skill+prompt jointly, evaluate on held-out data, keep frontier of variants, best program on a git branch.
- AutoSkill (ECNU-ICALK, MIT): extracts skills from dialogue/documents only when durable constraints appear; merge/version instead of duplicating; local skill manager triage discard/improve/merge/create.
- SkillClaw (AMAP-ML, MIT): session artifacts feed an evolve loop; auto-deduplicate and quality-improve the library; Summarize → Aggregate → Execute pipeline.
- CoEvoSkills (COLM 2026, Apache 2.0): generate → verify → refine with an independent surrogate verifier; fresh agent tests skill-only, no ground truth leakage; 62/85 skills validated.
- penguin-harness (Prism-Shadow, Apache 2.0): optimizer + parallel evaluators, keep a version only when it scores higher on benchmarks; 20+ RSI algorithms (OPRO, APE, ACE).

## Local rules derived

1. **Failure-first extraction**: after a NO_FINDING hunt or failed task, write what surface was checked and why it was dry into notes/memory before moving on; a repeated dead end is a skill bug.
2. **No noisy skills**: create/update a skill only for durable, reusable constraints or procedures (AutoSkill gate). One-off facts go to MEMORY.md, not a skill.
3. **Merge over duplicate**: before adding a skill, search existing library; if similar, improve/merge and note the change (bailian merge gate applies: strictly-better proof, rollback).
4. **Verify independently**: a skill edit is kept only if a fresh run/test shows improvement (CoEvoSkills/penguin rule); otherwise revert. Never grade your own homework with the same context.
5. **Held-out check**: test a revised hunt skill on a target not used to write it (EvoSkill frontier idea) before trusting it.
6. **Dedupe periodically**: library is 1,050+ skills; when merging new packs, skip name collisions, rename only genuinely different content (e.g. security-audit-cloudflare vs -php).
7. **Version by evidence**: record date + what outcome justified the change in the skill or memory, so stale guidance can be pruned.
