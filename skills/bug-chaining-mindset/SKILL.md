---
name: bug-chaining-mindset
description: Bug bounty tip saved by user 2026-12-13 — bots find bugs, humans find chains; business logic and chained bugs are the human edge. Use when triaging small findings or planning a hunt.
---

# Bots Find Bugs, Humans Find Chains

User-saved tip (2026-12-13): HackerOne paid $89.1M last year on 92,194 valid reports; bots take a bigger share of simple ones monthly. 58% of researchers in a HackerOne survey said AI misses business logic and chained bugs — that's the human edge. It won't last forever (XBOW already got paid chaining three Chrome bugs into one exploit). Learn now: read disclosed chains, ask why each step was needed, keep small findings, think in paths not bugs.

## How to apply here

1. **Keep small findings**: lows/info that look unreportable alone go into target notes as chain pieces, not the trash. (Pairs with lead-revisit skill.)
2. **Think in paths**: for each piece ask "what does this unlock next?" — e.g. open redirect + OAuth = token theft; IDOR read + email change = ATO (Nord TC-07 pattern); stored XSS + admin view = session/action abuse.
3. **Business logic first**: state machines, role transitions, pricing/credit flows, invite/accept flows, race conditions — scanner-blind areas.
4. **Chain before reporting**: a single low may pay $0; the same low as step 2 of an ATO chain pays P1. Check chain potential before drafting.
5. **Study disclosed chains**: when reviewing a target class, read 2-3 disclosed chain reports and note why each step was necessary.
6. Existing local skills: bug-chaining (Agentic-Bug-Hunter pack), finding-handler triage. This file is the mindset layer above them.
