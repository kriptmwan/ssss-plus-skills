---
name: owasp-top-10
description: OWASP Top 10 (2021) web and OWASP API Security Top 10 (2023) router for bug bounty hunting — maps each OWASP category to the installed hunt-* playbook skills, with bounty priorities.
---

# OWASP Top 10 — Bounty Hunting Router

Use this skill when a target, program, or finding needs to be mapped to an OWASP category, or when planning which vulnerability classes to hunt first on a web/API target. It routes each OWASP category to the installed playbook skill that covers it. OWASP content is CC BY-SA; this file is a router + summary, not a copy of the official guides. Official references: https://owasp.org/www-project-top-ten/ and https://owasp.org/API-Security/editions/2023/en/0x11-t10/

## Rule

Only test targets inside an authorized program scope, with your own accounts. OWASP categories are a map, not permission.

## OWASP Top 10:2021 (web) — verified against top10.owasp.org, 10 Dec 2026

| ID | Category | Bounty priority | Playbook skill(s) |
|---|---|---|---|
| A01 | Broken Access Control | HIGHEST — most bounty payouts (IDOR, privilege escalation) | hunt-idor, idor-broken-object-authorization, api-authorization-and-bola, hunt-auth-bypass, hunt-oauth |
| A02 | Cryptographic Failures | Medium | hunt-jwt-crypto, jwt-oauth-token-attacks, hunt-tls-network |
| A03 | Injection | High | hunt-sqli, sqli-sql-injection, hunt-nosqli, hunt-xss, xss-cross-site-scripting, hunt-ssti, cmdi-command-injection, hunt-ldap, hunt-xxe |
| A04 | Insecure Design | Medium — business logic | threat-model-generation, business-logic-vulnerabilities, hunt-business-logic |
| A05 | Security Misconfiguration | Medium | hunt-api-misconfig, hunt-cloud-misconfig, hunt-cors, cors-cross-origin-misconfiguration |
| A06 | Vulnerable and Outdated Components | Low-Medium | dependency-confusion, supply-chain-attack-recon |
| A07 | Identification and Authentication Failures | High | hunt-auth-bypass, hunt-forgot-password, hunt-mfa-bypass, hunt-brute-force, broken-authentication, authbypass-authentication-flaws |
| A08 | Software and Data Integrity Failures | Medium | cicd-security, deserialization-insecure, hunt-deserialization |
| A09 | Security Logging and Monitoring Failures | Low — detection-only, rarely a payable finding on its own | (none — document as supporting evidence) |
| A10 | Server-Side Request Forgery (SSRF) | High | hunt-ssrf, ssrf-server-side-request-forgery |

## OWASP API Security Top 10:2023 — verified against owasp.org, 10 Dec 2026

| ID | Category | Bounty priority | Playbook skill(s) |
|---|---|---|---|
| API1 | Broken Object Level Authorization (BOLA) | HIGHEST — the #1 API finding | hunt-idor, idor-broken-object-authorization, api-authorization-and-bola |
| API2 | Broken Authentication | High | hunt-auth-bypass, api-auth-and-jwt-abuse, hunt-jwt-crypto |
| API3 | Broken Object Property Level Authorization (BOPLA) | High — mass assignment + excessive data exposure | api-authorization-and-bola, hunt-graphql, graphql-and-hidden-parameters |
| API4 | Unrestricted Resource Consumption | Medium | hunt-race-condition, race-condition |
| API5 | Broken Function Level Authorization (BFLA) | High | hunt-auth-bypass, hunt-oauth |
| API6 | Unrestricted Access to Sensitive Business Flows | Medium — business logic abuse | business-logic-vulnerabilities, hunt-business-logic |
| API7 | Server Side Request Forgery (SSRF) | High | hunt-ssrf |
| API8 | Security Misconfiguration | Medium | hunt-api-misconfig, hunt-cloud-misconfig |
| API9 | Improper Inventory Management | Medium — shadow/zombie APIs | hunt-shadow-api, hunt-subdomain, subdomain-takeover |
| API10 | Unsafe Consumption of APIs | Low-Medium | hunt-rag-vector, llm-redteam |

## How to use on a hunt

1. Start with API1/A01 (BOLA/IDOR) — highest hit rate and payout on API-heavy programs.
2. Then API2/API3/A03 (auth, BOPLA, injection).
3. Use the playbook skill for the category — it holds the actual testing steps; this file only routes.
4. Cross-check with top-web-vulnerabilities (Top 100 reference), web-security-testing, and burp-suite-testing for workflow.

## Notes

- The 2021 web list is the current published edition; a 2025 release candidate exists at owasp.org/Top10/2025/ — re-check before citing the list in a report.
- The 2023 API list supersedes the 2019 edition (API3 fuses 2019's Excessive Data Exposure + Mass Assignment).
- A09 rarely pays alone; pair it with a concrete impact (e.g. no rate-limit logging enabling API4/API6 abuse).
