---
name: vibe-coded-repo-hunt
description: Bug bounty tip saved by user 2026-12-13 — hunt the tool that wrote the repo (lovable-tagger dork), vibe-coded repos have high rates of broken Supabase RLS and exposed service role keys. Scope gate first.
---

# Hunt the Tool That Wrote the Repo

User-saved tip (2026-12-13): don't hunt for leaked keys, hunt for the tool that wrote the repo. GitHub code search `"lovable-tagger" path:package.json` — Lovable injects that dependency into every project it generates; one query enumerates every vibe-coded repo. Scan of 640: 14.2% high-severity finding, 23.4% of Supabase ones had broken RLS, 3.9% had service role key in repo or read by browser.

## How to apply here (scope gate FIRST)

1. **Scope gate**: only test repos/apps belonging to a program in scope (bug bounty scope, or owner permission). Random vibe-coded apps are NOT in scope — findings there have no payout route and touching their Supabase data is unauthorized. Use the dork to find in-scope targets that were vibe-coded, or to assess a target's likely weaknesses.
2. Dorks: `"lovable-tagger" path:package.json`, plus other generators' fingerprints (v0, bolt, replit agent markers) scoped to target org/domain.
3. Weakness checklist for vibe-coded Supabase apps: RLS disabled/permissive policies (`USING (true)`), service_role key in client bundle/repo, anon key with write policies, storage buckets public, auth email confirm disabled, edge functions without auth check.
4. Proof: own test account, read/write only own rows unless program allows; stop at proof, redact keys, never exfiltrate other users' data.
5. Pairs with github-recon skill (dorks + local scanners) and supabase RLS checks in hunt skills.
