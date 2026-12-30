# State & business-logic hunt (user tip, 14 Dec 2026)
Own account/in-scope, draft only.
Web: race condition single-packet on one-time actions (voucher/points/withdraw, own balance only); mass assignment role/is_verified/balance in profile JSON; 2FA bypass (response tamper, skip to dashboard, token reuse); SSRF on URL import/webhook/PDF preview incl cloud metadata.
API: leaked swagger/openapi/graphql paths; GraphQL introspection + batching (OTP/rate-limit); BOLA/BFLA on old API versions + method swap; HPP duplicate params.
Web3: spot-price oracle + flash loan; rounding/div-before-mul share drain; proxy initializer re-call, missing onlyOwner/nonReentrant; Foundry invariant/stateful fuzz on fork. Hybrid: signature replay (no nonce/chainId), off-chain verify then backend execute.
Note: smart-contract items still pass SOUL audit gate (kill-switch, Foundry proof, net profit).

## JS attack-surface + authz matrix (user tip, 14 Dec 2026)
Extract routes/params/feature-flags from JS bundles + .map source reconstruction; API wordlist fuzzing (kiterunner-style) over classic dir lists; Arjun hidden params debug/admin/redirect_uri.
Autorize-style replay low-priv token over admin browsing (only where multi-account allowed); JSON type juggling otp:true, password $ne; single-packet race 15-20 on quota actions; rate-limit/WAF header + path-case variants only within program rules.
Workflow: skip middle steps in payment/reset flows, swap session mid-flow. ID wrapped in array {"id":[105]}.
