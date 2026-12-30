---
name: shodan-recon
description: >-
  Shodan/internet-exposure recon for authorized bug bounty targets:
  pattern-based dorks (default pages, setup wizards, open DevOps),
  origin-IP hunting behind CDN via favicon hash and cert CN, JARM
  fingerprint pivoting, forgotten staging/dev, and exposure monitoring.
  Use when program scope covers target infrastructure/subdomains, or
  user says shodan / exposure recon / origin IP.
---

# Shodan Recon — Exposures Before Everyone Else

Source: Gokuleswaran B, "Shodan Beyond Dorks" (Medium, Dec 2026),
expanded with standard practice. In-scope assets only.

## Gate

1. Confirm program scope covers infrastructure/subdomains/IPs; many
   programs exclude infra scanning or require UA/header + rate limits.
2. Random Shodan hit != authorized target. Verify ownership/scope
   (cert CN, hostname, org) before any probe.
3. Stop at proof of exposure. No default-cred login, no DB browsing,
   no data pull. Draft only, no auto-submit.
4. Shodan full search/alerts need API key (paid tiers); free tier is
   limited. Never ask user to paste API key in chat — Secure Vault.

## Pattern dorks (build your own)

Core idea: default page = unfinished setup = unmanaged server.
- http.title:"Setup Wizard", http.html:"Unlock Jenkins"
- http.html:"Welcome to Grafana", http.title:"Kubernetes Dashboard"
- product:"Elastic" port:9200, http.html:"Index of /.git"
- DevOps: port:5000 "Docker Registry", port:2375 product:"Docker",
  port:2379 product:"etcd", http.title:"Argo CD"/"SonarQube"/"Swagger UI"
Always constrain with target: ssl:"target", hostname:, org:, net:.

## Origin IP behind CDN/WAF

- Favicon mmh3 hash (base64 content) -> http.favicon.hash:<hash>
  -org:"Cloudflare, Inc."
- ssl.cert.subject.cn:target.com -org:"Cloudflare, Inc."
- Origin hit = lead; probing origin to bypass WAF only if program
  scope/rules allow direct-IP testing.

## Pivoting

- JARM TLS fingerprint: ssl.jarm:"<hash>" finds shadow/staging clones
  with same stack.
- Staging/dev: http.title:"staging" ssl:"target",
  http.html:"target" http.title:"Dev" -hostname:target.com
- Cross-engine: Censys (certs/ASN), FOFA icon_hash (Asia infra),
  ZoomEye/Netlas/LeakIX (misconfig/leaks), crt.sh (CT subdomains).

## Monitoring (needs Shodan plan)

Domain -> subdomains (subfinder + crt.sh) -> IPs (dnsx), strip CDN
IPs, create alert, enable triggers new_service/open_database/
vulnerable/uncommon, stream or notifier. Refresh IP list daily.
Reality: Shodan rescan lag hours-days; complement with own httpx.

## Triage

Kill: default page with no sensitive function, shared-hosting noise,
third-party SaaS, already-known, informational headers/banners.
Keep: unauth admin/dashboard/API docs with data, open DB/registry/
etcd, staging with prod data/config, origin bypassing WAF controls.
Score only after scope + proof; exposure reports duplicate fast.
