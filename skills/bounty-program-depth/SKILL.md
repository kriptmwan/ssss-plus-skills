# Bounty program depth (Medium @netmarauder, saved 14 Dec 2026)
- Pick one program with deep functionality/social features, stick with it; program-hopping = duplicates. Depth + familiarity surfaces bugs; watch new feature changes (untested ground).
- Use apps you already have mature accounts on; unlock premium tiers if allowed (less tested).
- Manual testing/business logic > recon tooling.
- Note everything; chain low findings before submitting (open redirect -> OAuth ATO; insecure token + XSS -> ATO). Alert-box XSS is not impact.
- Report: own words first, AI only for grammar; reproducible steps, annotated screenshots, short narrated video.

## Beginner consistency (Medium @atifwrite, 14 Dec 2026)
Understand app before payloads; focus access control + business logic over XSS/SQLi; small toolkit mastered; notes per program (scope, endpoints, roles, hypotheses, tested, next); duplicates/invalid are data, analyse why; consistent routine beats bursts.

## 100 rules highlights (@ArchAngelDDay, 14 Dec 2026)
Look for "No"s (every denial = bypass candidate); multi-tenant SaaS first; italics tag marker instead of XSS payload; 3h no-bug limit per target; mediums stack (6x$1k > 1x$5k crit), don't ignore small bugs; full list navigatingsecurity.net/blog/100-bug-bounty-tips

## 100 tips full list (user pasted 14 Dec 2026) — actionable subset
- New target: straight to User Management; invite existing user -> name leak? removed from own org?
- api/v2 -> try api/v1 and no version. UUID IDOR still valid (AC:H), find UUID-exposing endpoint.
- JS file changes = new functionality; subdomain refs in company/employee GitHub; Intercom boot with other email; second-degree IDOR; actuator endpoints; SSRF wherever app makes external request.
- Same bug different endpoints = separate reports. Old dupes retest after fix (+2 rep log signal).
- Program selection: pays well, active resolving, recent scope additions, few known issues, collaboration enabled, not awarded much recently.
