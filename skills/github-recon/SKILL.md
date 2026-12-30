---
name: github-recon
description: >-
  GitHub recon for authorized bug bounty targets: find leaked API keys,
  credentials, tokens, and sensitive data in public repositories via
  GitHub dorks, JSON keyword searches, org/repo enumeration, and automated
  secret scanners. Use when hunting a program whose scope includes the
  target's GitHub org/repos or leaked secrets, or when user says
  github recon / github dork / leak hunting.
---

# GitHub Recon — Leaked Secrets in Public Repos

Source: Lostsec, "GitHub Recon: The Underrated Technique to Discover
High-Impact Leaks in Bug Bounty" (infosecwriteups, May 2025), expanded
with standard practice. Only for targets in official program scope.

## Gate (before any search)

1. Confirm program scope covers GitHub org/repos or leaked credentials.
   Many programs list GitHub as out-of-scope or informational-only —
   check brief first (bug_bounty_target_preflight).
2. Never use a found credential beyond minimal proof-of-validity the
   program allows. Stop at proof, draft report, no auto-submit.
3. Redact secrets in notes/evidence; never paste raw keys in chat.

## Manual dorks (GitHub code search)

Basic: `"target.com" password`
JSON key-value format cuts noise: `"api_key": "target"` style queries,
e.g. `"target.com" "api_key"`, `"target.com" "secret"`.

Keyword set per target domain/org:
- password, passwd, secret, api_key, apikey, access_key, private_key
- token, bearer, authorization, client_secret, aws_secret_access_key
- BEGIN RSA PRIVATE KEY, BEGIN OPENSSH PRIVATE KEY, .env, credentials
- db_password, database_url, mongodb://, postgres://, redis://
- internal, staging, dev, admin + target domain

Filters: `org:<target-org>`, `repo:<owner>/<repo>`, `language:`,
`filename:.env`, `filename:config`, `extension:pem|key|json|yml`,
`path:`, `in:file`, sort by recently indexed.

## Enumeration

- Target org: list public repos, forks, gists of employees (only if
  scope allows), archived/renamed repos, commit history (deleted files
  still in history), GitHub Actions logs/artifacts if public.
- Related names: product names, internal codenames from JS bundles,
  subsidiary domains, mobile app package names.
- Search engines: site:github.com "target.com" + keyword (index lag
  differs from GitHub search).

## Automated scanners (local, on cloned in-scope repos)

- gitleaks, trufflehog (verified-only mode), git-secrets, detect-secrets.
- Scan full history, not just HEAD. Triage: live vs revoked vs test/
  dummy keys. Dummy/example keys = informational, kill.
- Check entropy + provider format (AKIA..., ghp_..., sk-..., xoxb-...).

## Validation & triage

- Kill: public client keys (Firebase apiKey, Stripe publishable, map
  keys), test fixtures, already-revoked, in Known Issues.
- Prove impact minimally per program rules: key type, privilege level,
  what it unlocks — without accessing other users' data.
- Score only after proof; leaked-secret reports duplicate fast, check
  recency (commit date, indexed date) before drafting.

## Output

Draft only: repo URL + file + commit, secret type (redacted), scope
clause covering it, impact proof, remediation (revoke/rotate, history
purge). Never auto-submit.
