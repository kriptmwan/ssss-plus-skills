---
name: lead-revisit
description: Bug bounty tip saved by user 2026-12-13 — first bounty is probably already in your notes; revisit dropped leads and push each to bug or explained dead end instead of opening new targets.
---

# Lead Revisit — Finish Old Leads

User-saved tip (2026-12-13): "The secret to your first bounty is probably already in your notes. Three months of hunting leaves a trail. The weird response you didn't understand. The 403 that only showed up for one role. The bug that half worked and you moved on. Stop opening new targets for a week. Go back through everything from the last three months. Pick the best three to five leads. Then push each one until it's a bug or a dead end you can explain. Read more JS around it. Try every role. Try the old API version. Try the mobile app. Chain it with that low you never reported. Most beginners don't fail for lack of leads. They fail because they drop every lead at 70%. The first payout usually isn't a new find. It's an old one you finally finished."

## How to apply here

1. Before opening a new target, scan hunt notes (`~/workspace/hunt-sweep/*/hunt-notes.md`, MEMORY.md) for leads stopped by a blocker rather than a proven dead end: untested surface, missing tooling, WAF/IP block, unconfirmed vector, profit unproven.
2. Pick top 3-5 by reward × closeness to proof. Push each to a verdict: candidate with evidence, or dead end explained with numbers/observations.
3. Tactics per lead: read more JS around it, try every role available, old API version, mobile app surface, chain with unreported lows.
4. Record verdict in a dated revisit note in the target folder; update memory so closed leads stay closed.
5. Stop at draft; never auto-submit findings.

## First application (2026-12-13)

- Convex wrapper mismatch: DEAD with numbers (cvxCRV -57% discount kills the 0.1% leak).
- Nord TC-10 / UA route and Emsisoft CSRF/API surface: revisit in progress.
- Next candidates if needed: Betterteam applicant→staff (WAF-blocked, unconfirmed), Fintual authenticated GraphQL (blocked), BugEx MEXC signup stall.
