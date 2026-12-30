# Smart-contract economic audit (user tip, 14 Dec 2026)
Complements SOUL audit gate; gate still decides report/no-report.
Patterns: ERC-4626 first-depositor inflation (1 wei + donation -> victim 0 shares); read-only reentrancy via view during ETH/ERC777 callback; spot oracle flash-loan + Chainlink stale updatedAt + L2 sequencer uptime; weird ERC20 (fee-on-transfer, rebasing, no bool return, extreme decimals); rounding direction must favour protocol.
Workflow: invariants first, Slither/Aderyn only for call-graph/access map (not findings), manual money-flow CEI, Foundry fork PoC asserting net profit. Local fork only, never mainnet/testnet exploit tx. Check known issues + prior audits first.
