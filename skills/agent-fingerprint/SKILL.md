---
name: agent-fingerprint
description: >-
  How AI pentest agents get fingerprinted from the target side, and
  how to hunt inside program rules without tripping AI/scanner
  rejection: UA/header markers, behavioural signals (retry rate,
  path depth, auth-endpoint share), and attribution limits.
  Source Raven-Gt/ai-agent-attack-signatures (MIT).
---

# Agent Fingerprint — Staying Attributable-Proof Within Rules

65 AI-pentest frameworks audited; only 12 leave attributable
target-side fingerprint. 618 signatures, 66 deployable T1
(31 UA, 25 body, 5 path, 5 header). Agents delegating to generic
tools (curl/ffuf/nuclei/sqlmap) are indistinguishable from humans
running same tools.

## Behavioural signals defenders measure

- Failed requests 43% agent vs 97% scanner vs 64% attacker
- Same endpoint retried after failure 19.5% vs 0.34% scanner (53x)
- Mean path depth 4.03 vs 1.0 scanner (agent follows interface)
- Auth endpoints 14.9% of requests vs 1.4% scanner
- Discovery endpoints only 3.5% vs 40% real attacker
- Few distinct targets per actor (3 vs scanner 4,548)

## Rules for our hunts

1. Program UA/header requirements win: if program mandates UA with
   email/handle (Nord, Xsolla, JET), use exactly that. Never spoof
   to hide; attribution by design is compliance, not exposure.
2. Where AI/scanner reports are rejected (Kraken, Convex, Emsisoft):
   evidence must be manual-quality — single precise PoC, owner-side
   state proof, no scanner output, no bulk payloads.
3. Throttle ~1 req/s/endpoint, vary order, stop after proof.
   Retry storms and deep auth-endpoint hammering are the loudest
   agent signals and can trip WAF/rate-limit bans.
4. Prefer generic tooling paths already allowed by program; avoid
   framework-default UAs/markers from agent tools.
5. Never use fingerprint knowledge to evade program rules, bans,
   or rate limits — only to stay within stated testing rules.
