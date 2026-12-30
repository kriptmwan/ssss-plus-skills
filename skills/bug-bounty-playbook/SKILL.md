---
name: bug-bounty-playbook
description: "User-supplied Bug Bounty Playbook & Execution Rules (saved 23 Dec 2026, add-on sections 6-9 same day; section 10 addendum 27 Dec 2026 paraphrased delta: EV selection valid% vs paid%, kill criteria, 6-gate falsification REJECT/HOLD/PASS, authorization-oracle table, variant analysis, WSTG coverage ledger, deployed-vs-repo check): scope-first guardrails, anti-slop manual validation (reproduce 2-3x clean session), 50/50 finding=reporting, recon/attack-surface discovery, deep target mapping (auth lifecycle, roles matrix, API versioning, hidden JS routes), high-ROI angles (parameter tampering/BOLA/mass assignment, BFLA read-only bypass, auth/cache, SSRF, NoSQLi, LFI session files, homoglyph), escalation chaining and duplicate horizontal pivot, advanced logic/auth/modern-stack angles (race conditions, OAuth pre-takeover, GraphQL, password reset/invite, 403/401 normalization bypass, dangling DNS/cloud buckets), differential proof reporting, Web3/smart-contract audit (local-fork mandate, invariant-first, access-control/proxy, vault/math, oracle/flash-loan, reentrancy variants, signature/replay), advanced IDOR/BOLA 3-account isolation matrix and filter-bypass tricks. Use for Web2/API and Web3 bounty hunts. Subordinate to official program scope/rules, SSS+ Elite gate, and SOUL.md Multi-Chain Audit Gate for smart contracts; own test accounts only; draft-only until user gases submit."
sources: user message 23 Dec 2026
---

# Bug Bounty Playbook & Execution Rules

Saved 23 Dec 2026 from user-supplied playbook. Wajib diterapkan
sebagai aturan riset, **di bawah** hierarki berikut.

## Authority order (non-negotiable — playbook tidak override)

1. **Scope & aturan resmi program target menang mutlak.** Teknik di
   playbook ini (scanner/nuclei, Shodan, SSRF internal/metadata,
   method replay destruktif, dsb.) hanya boleh dipakai bila scope
   program secara eksplisit mengizinkannya (ALLOW). Bila program
   melarang automated scanning / SSRF ke internal / dsb., teknik itu
   BLOCK untuk target tersebut — jangan dijalankan.
2. **SSS+ Elite gate** (master spec user) tetap gate utama:
   scope/authorization decision ALLOW/BLOCK/CLARIFY sebelum active
   testing, anti-duplikat dulu baru kerja, akun test sendiri/data
   sintetis, rate-limit terukur, stop-at-proof, coverage
   CONFIRMED/INCOMPLETE/BLOCKED/NO_FINDING (INCOMPLETE/BLOCKED
   jangan dilabeli NO_FINDING).
3. **Draft-only:** finding terverifikasi berhenti di draft sampai user
   memberi gas eksplisit untuk submit laporan itu. Kecepatan tidak
   mengalahkan scope.
4. **Validasi manual wajib:** tidak ada laporan dari output
   scanner/LLM mentah. Pahami root cause, reproduksi manual
   2–3x dari sesi/akun bersih sebelum drafting.
5. Batasan keras tetap: tanpa DoS/beban tinggi, tanpa brute-force,
   tanpa menyentuh aset out-of-scope / data user lain, tanpa
   destruktif pada akun/produksi orang lain. Uji hanya akun sendiri.
6. Payout gate tidak berubah: payout terbukti, hadiah besar,
   gratis/self-hosted diutamakan; sulit/bayar/ribet = skip + catat.

---

## 1. Scope & Operational Guardrails (Anti-Slop)

- **Strict Scope Validation:** Always verify target domains,
  wildcards, ASN/IP ownership, and out-of-scope exclusions before
  scanning or sending payloads. Never test out-of-scope assets.
- **No Blind Automation:** Do not rely on raw scanner/LLM outputs.
  Understand the root cause of every potential finding.
- **Mandatory Reproduction:** Manually reproduce every finding at
  least **2–3 times** from a clean session/account before drafting
  a report.
- **50/50 Rule (Finding = Reporting):** Every report draft must
  include:
  1. Clear Title (`[Vulnerability Class] on [Endpoint] allows [Impact]`)
  2. Numbered, deterministic reproduction steps
  3. Clean HTTP Request/Response PoC
  4. Concrete business/security impact

## 2. Recon & Attack Surface Discovery

- **Subdomain & Status Triage:**
  - Enumerate subdomains and probe HTTP status codes
    (`200, 301, 302, 401, 403, 404`) into `subs.txt`.
    *(Hanya bila program mengizinkan recon aktif; rate-limit
    terukur sesuai TOOLS.md, mis. httpx/katana `-rl 10`.)*
  - Extract historical URLs (`waybackurls` / `gau`) and active JS
    bundles, then grep high-value parameters:
    `token=`, `eyJh`, `subscribe`, `unsubscribe`, `verify`,
    `redirect`, `url=`, `file=`, `page=`, `role=`, `user_id=`.
- **Infrastructure & CVE Hunting:**
  - Enumerate target IPs via Shodan (verify scope ownership first),
    save to TXT, and run targeted `nuclei` templates for known CVEs
    and misconfigurations.
    *(Hanya in-scope + program mengizinkan template scanning;
    nuclei rate-limit terukur, User-Agent program bila ditentukan.
    Program yang melarang scanner = BLOCK, jangan jalankan.)*
- **Fresh Feature Priority:** Prioritize newly deployed endpoints,
  recent UI/API changes, and non-mainline features (exports,
  invites, billing, settings).

## 3. Deep Target Mapping ("Go Deep")

For any primary target, systematically map and document:

- **Authentication Lifecycle:** Login, session creation, password
  reset, "remember me", logout, and token revocation (verify if old
  sessions/tokens actually invalidate).
- **Roles & Permissions Matrix:** Map every user role (`admin`,
  `editor`, `member`, `read-only`) and test cross-role access.
  *(Akun/role milik sendiri saja.)*
- **API Versioning:** Check if legacy endpoints (`/v1/`, `/beta/`)
  remain active with weaker validation than current versions (`/v2/`).
- **Hidden JS Routes:** Extract undocumented API routes and
  parameters directly from front-end JS bundles.

## 4. High-ROI Vulnerability Testing Angles

- **API & Parameter Tampering (Beyond the UI):**
  - Inspect raw proxy/Network traffic rather than trusting UI
    restrictions.
  - Inject or modify hidden parameters (`user_id`, `role`,
    `is_admin`, `price`, `status`) to test for IDOR/BOLA and Mass
    Assignment. *(Objek/akun uji sendiri; berhenti di bukti
    minimal, jangan akses data user lain.)*
- **Broken Function Level Authorization (Read-Only Bypass):**
  - Never trust "read-only" or viewer tokens. Replay `GET` requests
    using `POST`, `PUT`, `PATCH`, and `DELETE` methods to check if
    the backend enforces action permissions, not just token validity.
    *(Method destruktif hanya pada resource milik sendiri yang
    memang boleh diubah/dihapus; jangan DELETE data bersama/produksi.)*
- **Auth & Cache Misconfiguration:**
  - Inspect `/login`, `/api/token`, and `/oauth/token` responses.
    Check if tokens/JWTs are returned in bodies without
    `Cache-Control: no-store` or get stored by shared caches/CDNs
    (`CF-Cache-Status: HIT`, `X-Cache: HIT`).
- **SSRF (Internal vs. External):**
  - On any URL fetcher, webhook, preview generator, or PDF
    renderer, test out-of-band external callbacks first, then probe
    internal services (`127.0.0.1`, private subnets) and cloud
    metadata (`169.254.169.254`, including AWS IMDSv2 token
    endpoints).
    *(Internal/metadata probing HANYA bila scope program eksplisit
    mengizinkan; banyak program melarangnya — bila ragu/ambigu,
    CLARIFY dulu, jangan probe. Bukti OOB eksternal milik sendiri
    biasanya cukup untuk draft; stop-at-proof, jangan eksfiltrasi
    kredensial cloud.)*
- **NoSQL Injection:**
  - On JSON APIs, login forms, and search filters (MongoDB/document
    stores), test object injection in JSON bodies
    (`{"username":{"$ne":null},"password":{"$ne":null}}`,
    `{"$gt":""}`) and query strings (`?user[$ne]=admin`).
    *(Akun sendiri; jangan bypass masuk akun orang lain — bukti
    cukup di akun/sesi uji sendiri.)*
- **LFI via Session Files:**
  - On PHP apps with `?page=` or `?file=` parameters, check if
    user-controlled input (headers, profile fields) is written to
    `/tmp/sess_<PHPSESSID>` and can be included.
    *(Sesi sendiri saja.)*
- **Homoglyph & Filter Bypasses:**
  - Test visual/Unicode character substitutions (`l -> 1`, `o -> 0`,
    `rn -> m`, lookalike Unicode chars) on usernames, domain
    allowlists, and input filters.

## 5. Escalation & Duplicate Pivot Strategy

- **Chain Low Bugs into High/Critical:**
  - `Missing Auth / Info Leak` + `IDOR` -> Account Takeover / Mass
    Data Exposure
  - `XSS` + `Missing Re-Auth on Sensitive Actions` -> Account
    Takeover
  - `Open Redirect` + `OAuth Flow` -> Token Theft
  - *(Chain harus terbukti end-to-end di akun sendiri, bukan
    hipotesis; satu laporan satu bug kecuali chain dijelaskan.)*
- **Duplicate = Compass (Horizontal Pivot):**
  - Never abandon a target after a duplicate. Immediately test the
    exact same bug class on:
    1. Sibling endpoints
    2. Other user roles
    3. Older API versions (`/v1/`)
    4. Mobile app APIs
  - *(Tetap anti-duplikat: cek known-issues/disclosed/rejected log
    dulu; pivot hanya ke permukaan yang belum tercatat gugur.
    Kill-switch SSS+/audit tetap berlaku: privileged-role-only,
    rounding dust, soft-guardrail tanpa direct loss = buang.)*

## 6. Advanced Logic, Auth & Modern Stack Angles (Add-on)

- **Race Conditions (Concurrency):** Test one-time actions
  (coupons, referrals, balance transfers, vote/limit endpoints)
  with parallel concurrent requests to detect TOCTOU/race flaws.
  *(Akun/saldo/kupon uji sendiri saja; concurrency terukur —
  jangan jadi beban/DoS, patuhi rate-limit program. Bukti =
  differential: aksi sekali-pakai berhasil >1x di akun sendiri,
  reproduksi 2–3x sesi bersih; stop-at-proof, jangan kuras
  saldo/kuota bersama.)*
- **OAuth & Account Pre-Takeover:** Test if registering an
  unverified email/password account allows automatic account
  linking when the victim later signs in via OAuth/SSO.
  *(Hanya dengan dua identitas uji milik sendiri — email/password
  unverified sendiri + OAuth/SSO sendiri dengan email sama.
  Jangan pakai email orang lain.)*
- **GraphQL Testing:** On `/graphql` endpoints, check if
  introspection is enabled, map hidden mutations, and test query
  batching/aliasing against rate-limited actions (e.g., OTP
  verification).
  *(Introspection aktif sendiri umumnya informational — jangan
  report apa adanya; nilai ada di mutation/otorisasi di baliknya.
  Batching/aliasing vs OTP hanya pada akun/nomor uji sendiri,
  terukur, berhenti di bukti bypass limit; jangan brute-force
  OTP akun mana pun.)*
- **Password Reset & Invite Flows:** Check for Host Header
  poisoning in reset links, reusable/unrevoked invite tokens,
  and token leakage via `Referer` headers.
  *(Reset/invite hanya ke email/akun uji sendiri. Host-header
  poisoning dibuktikan dari link yang diterima mailbox sendiri;
  jangan kirim reset ke user lain.)*
- **403/401 Normalization Bypasses:** Test path
  traversal/normalization tricks (`/admin..;/`, `/%2e/admin`,
  case switching) and routing headers (`X-Original-URL`,
  `X-Rewrite-URL`) on restricted endpoints.
  *(Hanya endpoint in-scope; bypass terbukti bila differential
  jelas: baseline 401/403 vs varian 200 dengan data/fungsi
  terlarang di akun sendiri. Sekadar status berubah tanpa akses
  nyata = bukan finding.)*
- **Dangling DNS & Cloud Buckets:** Check CNAME records of
  non-resolving subdomains for unclaimed third-party services
  and test permissions on any cloud storage URLs found in JS
  bundles.
  *(Pasif dulu: cek CNAME/bucket permission tanpa klaim. Jangan
  takeover subdomain/bucket atau upload konten tanpa izin
  eksplisit program — banyak program melarang klaim; bila ragu,
  CLARIFY, draft dari bukti dangling saja. Bucket: baca listing
  publik cukup, jangan unduh data user lain.)*

## 7. AI Agent Reporting Precision

- **Differential Proof Required:** Always capture and compare
  baseline responses (authorized vs.
  unauthorized/unauthenticated) to eliminate false positives
  before drafting any report.
  *(Wajib untuk semua kandidat: baseline sah vs tidak sah/
  unauthenticated, status + body pembeda, dari sesi bersih,
  reproduksi 2–3x. Tanpa differential yang jelas, kandidat
  belum finding — jangan draft sebagai finding, catat sebagai
  lead/INCOMPLETE.)*

## 8. Web3 & Smart Contract Audit Playbook

*(Bagian ini di bawah Bagian 5 SOUL.md Multi-Chain Audit Gate +
`skills/solidity-audit.md` — gate itu yang menang bila beda.
Kill-switch tetap: butuh role istimewa, rounding dust tanpa
dampak bersih, deploy misconfig, revert biasa, soft-guardrail
oracle flag/rate limiter/pause/flow tanpa direct theft terbukti
= buang. Satu ekosistem per sesi, NO_FINDING itu sukses,
jangan paksa finding. Anti-duplikat/known-issues dulu.)*

- **Strict Local-Fork Mandate:** Never test exploits on live
  mainnets. Reproduce and prove every finding on a local mainnet
  fork (Foundry `forge test` / Anvil) showing concrete profit or
  invariant breakage.
  *(EVM: Foundry fork sebagai EOA baru tanpa role khusus;
  dilarang `vm.prank` ke akun istimewa, `vm.store` ke target,
  atau ubah kode target. Solana: LiteSVM/Mollusk/
  solana-program-test. BTC: bitcoind regtest. Dilarang
  substitusi simulasi Python/TS sebagai bukti. Profit wajib
  bersih setelah fee/slippage/gas/flash-loan, atau dana
  terkunci permanen. Catatan eksekusi VM: clone/build/test repo
  pihak ketiga kena execution-risk check — tanpa override
  eksplisit user untuk item itu, audit hanya plain-read/static
  dan jangan klaim bukti fork; kandidat yang lolos gate static
  baru diajukan untuk override PoC fork.)*
- **Invariant-First Analysis:** Define the protocol's core
  accounting invariants first (e.g.,
  `totalAssets >= sum(userShares)`), then trace every external
  function for paths that violate them.
  *(Tulis 3–5 invariant integritas dana sebelum mencari celah;
  petakan saldo/UTXO/posisi nyata vs akuntansi internal, urutan
  update state, asumsi aset, alur lintas-fungsi A -> B -> A.
  Jangan mulai dari warning linter/static analyzer atau
  checklist sintaks. Dahulukan logika akuntansi inti,
  jalur peg/exit, diff upgrade/fork.)*
- **High-Priority Smart Contract Bug Classes:**
  - **Access Control & Proxy Flaws:** Uninitialized
    `initialize()` functions, missing role/owner modifiers on
    state-changing functions, and unprotected delegatecalls.
    *(Hanya bila bisa dieksploitasi EOA tanpa privilege;
    jalur yang butuh owner/admin/operator/guardian/pauser/
    governance/multisig = kill-switch, buang.)*
  - **Vault & Math Precision:** ERC-4626 first-depositor
    inflation attacks, rounding direction errors favoring the
    user, and fee-on-transfer / rebasing token accounting
    mismatches.
    *(Selisih debu 1–10 wei tanpa pengulangan berdampak bersih
    setelah gas/fee = buang. Donasi yang merugikan donor
    sendiri / first-deposit yang sudah known-issue program =
    bukan finding.)*
  - **Oracle & Flash Loan Vectors:** Spot price reliance on AMM
    reserves instead of TWAP/Chainlink, missing
    stale-price/sequencer checks, and flash-loan
    governance/collateral manipulation.
    *(Price manipulation yang dilarang/OOS di aturan program =
    BLOCK. Soft-guardrail oracle flag/staleness tanpa direct
    theft terbukti = buang, apalagi selama cooldown
    soft-guardrail berlaku.)*
  - **Reentrancy Variants:** Classic, cross-function,
    cross-contract, and read-only reentrancy via stale `view`
    functions during external calls.
  - **Signature & Replay Issues:** Missing nonce increments,
    missing `chainId` or contract address in EIP-712 hashes,
    and signature malleability.
    *(Bukti wajib di runtime asli/fork; kandidat theoretical/
    developer-misuse atau same-root-cause known issue = buang,
    jangan draft sebagai finding berbayar.)*
  - *(Adversarial triage wajib sebelum draft: tulis 3 alasan
    terkuat juri menjatuhkan ke Invalid/Duplicate/
    Informational; satu argumen masih kuat = buang. Skor hanya
    setelah lolos invariant + kill-switch + bukti runtime;
    gagal = skor 0.)*

## 9. Advanced IDOR / BOLA & Pentest Methodology

*(Semua akun/objek uji milik sendiri. "Victim" di bagian ini =
akun uji sendiri yang berperan sebagai pemilik resource, bukan
user nyata. Berhenti di bukti minimal differential, jangan
akses/ubah/hapus data user lain. Bila program melarang
multi-account atau membatasi jumlah akun uji, aturan program
menang — pakai konteks yang diizinkan saja dan catat sisanya
INCOMPLETE, bukan NO_FINDING.)*

- **3-Account Isolation Matrix:** Always test access control
  across three distinct contexts:
  1. `Account A` (Resource Owner / Org Admin)
  2. `Account B` (Same-Tenant / Low-Privilege Member)
  3. `Account C` (Cross-Tenant / Unrelated External User)
  *(Ketiganya akun uji sendiri, sesi terpisah bersih. Differential
  proof wajib per sel matriks: A sah 200 vs B/C tidak sah
  401/403/404 baseline, lalu varian uji. Tanpa differential
  jelas = lead/INCOMPLETE, bukan finding. Reproduksi 2–3x.)*
- **High-Yield IDOR Surfaces:** Prioritize secondary endpoints
  over basic profile reads—test **CSV/PDF exports, invoices,
  presigned file URLs, bulk/batch endpoints
  (`{"ids": [...]}`), audit logs, and webhook configs**.
  *(Export/invoice/presigned URL hanya untuk resource akun uji
  sendiri; presigned URL jangan disebar, jangan unduh file
  user lain. Webhook config hanya endpoint milik sendiri.)*
- **IDOR Filter Bypass Tricks:**
  - **HTTP Parameter Pollution (HPP) & Type Juggling:** Test
    `id=victim` alongside `id[]=victim`,
    `id=attacker&id=victim`, string vs. integer (`"102"` vs
    `102`), or nested objects `{"id": 102}`.
    *(`victim`/`attacker` = ID resource akun uji sendiri A vs
    B/C. Rate-limit terukur, jangan fuzzing massal.)*
  - **UUID Harvesting & Predictability:** Check if UUIDs are
    time-based (UUIDv1) or leaked via public endpoints,
    GraphQL nodes, or file paths.
    *(Panen hanya UUID akun/resource uji sendiri + yang memang
    publik by-design; jangan enumerasi UUID user lain.
    Predictability saja tanpa akses terbukti ke resource uji
    sendiri lintas akun = lead, bukan finding.)*
  - **Second-Order IDOR:** Inject a victim's object ID into
    stored settings/templates and trigger async jobs or exports
    to read/modify the victim's resource.
    *(Object ID yang di-inject = milik akun uji sendiri A,
    pemicu dari akun uji sendiri B/C; job/export hasil hanya
    dibaca untuk verifikasi differential, lalu bersihkan
    setting/template uji sendiri.)*

---

## Cara pakai bersama skill lain

- Gate awal target: `bug_bounty_target_preflight` + SSS+ scope
  decision. Playbook ini = metode eksekusi setelah ALLOW.
- Kedalaman satu aset: `vivek-asset-first-bounty` (4–5 ronde,
  PoC-or-nothing) tetap berlaku; playbook ini mengisi sudut uji
  per ronde.
- Smart contract: Bagian 5 SOUL.md (Multi-Chain Audit Gate) +
  `skills/solidity-audit.md` yang menang; Bagian 8 playbook ini
  mengisi sudut uji di bawah gate itu, bukan menggantikannya.
- Laporan: format 50/50 di atas + struktur laporan bounty user
  (judul spesifik, repro dari nol, PoC copy-paste fresh-session,
  severity jujur, dampak realistis, rekomendasi, CWE/OWASP).
  Draft-only sampai gas submit user.

---

## 10. Addendum Delta — Seleksi EV, Falsifikasi & Ledger Bukti (27 Dec 2026)

*(Pola di bawah hasil parafrase dari review skill eksternal
aldi-pranata/bug-bounty-hunt-skill 27 Dec 2026; repo itu tanpa
LICENSE, jadi tidak ada teks yang disalin. Addendum ini di bawah
hierarki yang sama: scope resmi > SSS+ > SOUL.md. Yang TIDAK
diadopsi dari sumber: izin KYC asal submit gratis (gate kita tetap
lindungi slot KYC / no-KYC-awal), larangan test live network /
fokus Immunefi-Cantina saja (lane utama kita Web2 live own-account
differential + direct/self-hosted), dan asumsi clone+build bebas
(execution-risk gate VM tetap: plain-read/static tanpa override
eksplisit user per item). Payout-terbukti, proteksi quota/rep
HackerOne, dan koordinasi lane anti-duplikat tetap filter keras
kita, tidak dilonggarkan addendum ini.)*

### 10.1 Nilai harapan sebelum bakar waktu/quota

- Sebelum masuk lane / sebelum submit, tulis estimasi kasar:
  `EV ≈ P(valid) × P(bukan duplikat) × E[bounty | valid]`,
  dikurangi biaya waktu, quota, dan risiko rep/KYC.
  Angka tidak perlu presisi; gunanya memaksa asumsi terlihat.
- Pisahkan dua probabilitas yang sering dicampur:
  **valid%** (triage menerima sebagai bug nyata in-scope) vs
  **paid%** (valid itu benar-benar dibayar, bukan informative/
  known-issue/no-bounty). Kandidat valid% tinggi tapi paid%
  rendah (kelas sering informative, program discretionary tanpa
  bukti payout) turun prioritasnya.
- Tulis **kill criterion** di awal lane, contoh: tiga kandidat
  beruntun gugur duplikat/known-issue; triage diam melewati SLA
  program; timebox habis tanpa permukaan auth yang bisa diuji
  differential; gate kartu/deposit/KYC-awal muncul. Kena kill
  criterion = berhenti, catat alasan, pindah lane — bukan
  menambah ronde tanpa delta.

### 10.2 Gerbang falsifikasi kandidat

- Setiap kandidat melewati enam cek berurutan, hasil tiap cek
  salah satu dari **REJECT / HOLD / PASS**:
  1. In-scope persis (asset, versi, network, akun uji)?
  2. Bukan known-issue / disclosed / rejected-log / lane orang?
  3. Differential baseline sah vs tidak sah jelas?
  4. Reproduksi manual 2–3x sesi bersih stabil?
  5. Impact konkret ke akun/resource uji sendiri, bukan teori?
  6. Lolos adversarial triage (3 alasan downgrade terkuat)?
- Satu REJECT = buang + catat pola gugurnya. HOLD = lead/
  INCOMPLETE, belum boleh draft sebagai finding; tulis bukti
  apa yang kurang untuk naik PASS. Contoh HOLD eksplisit:
  ID-swap baru terbukti di satu akun sendiri tanpa konteks
  lintas-akun/tenant — itu belum BOLA terbukti.
- Simpan **hypothesis log** per lane: hipotesis, cek yang
  dijalankan, hasil, dan keputusan REJECT/HOLD/PASS + tanggal.
  Log ini yang mencegah hipotesis gugur diulang di ronde/
  sweep berikutnya.

### 10.3 Tabel oracle otorisasi sebagai format bukti

- Untuk permukaan auth, bukti differential diringkas dalam
  tabel, satu baris per endpoint yang diuji:

  | endpoint | method | konteks auth | authz ditegakkan? | bukti |
  |---|---|---|---|---|
  | `/api/...` | GET | A owner / B same-tenant / C cross-tenant / unauth | ya/tidak | status + potongan body pembeda |

- Tabel ini pelengkap Bagian 7 (differential proof) dan
  Bagian 9 (matriks 3 akun): baris tanpa baseline pembanding
  tidak dihitung bukti. Status berubah saja tanpa data/fungsi
  terlarang yang terbaca = bukan finding.

### 10.4 Variant analysis & diff segar

- Satu bug/lead terbukti di satu tempat: generalisasi **satu
  elemen saja** per varian (endpoint sibling, role lain, versi
  API lama, parameter sekelas), ukur apakah varian ikut kena.
  Berhenti bila mayoritas varian cuma noise (patokan kasar:
  >50% hasil tidak bisa dibedakan dari baseline) — lanjut
  memaksa varian setelah itu membuang quota/waktu.
- Prioritaskan **diff commit/rilis segar** yang menyentuh auth,
  signing, session, atau accounting: baca perubahan itu lebih
  dulu dibanding permukaan lama yang sudah jenuh. Delta nyata
  (commit/scope/reward baru) juga syarat re-check target lama.

### 10.5 Ledger coverage per kategori

- Per target, catat coverage per kategori uji (acuannya boleh
  taksonomi WSTG: info gathering, config, identity, authn,
  authz, session, input validation, error handling, crypto,
  business logic, client-side, API) dengan status:
  **checked-clean** (diuji, bersih, sebut bukti singkat),
  **candidate** (lead/HOLD, sebut bukti kurangnya), atau
  **NA** (tidak berlaku / BLOCKED, sebut alasannya).
- Ledger ini memperkuat label coverage SSS+: target baru boleh
  disebut NO_FINDING bila kategori relevan checked-clean;
  kategori candidate/NA karena auth wall, gate kartu, atau
  scope ambigu = INCOMPLETE/BLOCKED, jangan dilabeli bersih.

### 10.6 Cek konsistensi deploy & kanal report

- Sebelum klaim atas kode: cocokkan **source yang ter-deploy**
  (versi/build/commit yang live) dengan commit repo yang
  diaudit. Temuan di commit yang belum/tidak ter-deploy =
  HOLD sampai terbukti live atau program menerima report
  source-only.
- Sebelum kirim report via email: verifikasi domain penerima
  memang milik program (security.txt / policy resmi) dan
  mailbox-nya hidup (MX ada), supaya PoC tidak nyasar ke
  pihak ketiga. Kanal tidak terverifikasi = jangan kirim
  detail PoC, klarifikasi dulu lewat kanal resmi lain.
- Checklist stack SaaS/BaaS bila target memakainya (mis.
  Supabase/Firebase): aturan akses row/document-level (RLS/
  security rules) diuji differential antar akun uji sendiri,
  key publik/anon tidak boleh membaca/menulis data tenant
  lain, storage bucket policy sama ketatnya dengan tabel.
  Bukti tetap differential own-account, bukan enumerasi data
  user lain.
- Untuk lane plugin/package (Patchstack/npm sejenis): gate
  default-config + instalasi tipikal tetap berlaku — flaw yang
  butuh fitur non-default diaktifkan admin = REJECT di gerbang
  10.2, jangan draft.
