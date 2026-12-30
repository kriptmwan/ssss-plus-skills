---
name: ssss-plus-bounty-master
description: "SSSS+ Master Router — kompilasi seluruh skill bounty lokal jadi satu pintu masuk (30 Dec 2026). SSSS+ = Scope-lock, Sejarah/history-check, Surface-mapping, Serangan terarah (maks 3 class/sesi), Saring falsifikasi, Submit-held. Menggabungkan SSS+ Elite (master spec user 19 Dec 2026), Workflow V2.0, bug-bounty-playbook 1-10, bugbounty-skillpack-nol, hexbrain-history-intel, strix-vuln-playbooks, api-security-testing, web-app-penetration-testing, owasp-top-10-testing, find-security-vulnerabilities-in-code, vivek-asset-first-bounty, bb-methodology, dan router ke skill spesialis lokal (hunt-*, api-*, recon, web3, AI/MCP, report). Use at EVERY bounty session start, target switch, or when lost. Subordinate to official program scope/rules (menang mutlak), then SSS+/SOUL.md; own test accounts only; draft-only until user gases submit; IDOR/BOLA/ATO <$500 skip, Solidity <$500 gas, fokus RCE/critical, rekomendasi LANJUT/SKIP wajib."
sources: "Kompilasi orisinal 30 Dec 2026 dari skill lokal yang sudah terpasang di ~/workspace/custom-skills/ (1086 skill; subset bounty dirutekan di bawah). Provenance tiap lane tetap di file aslinya: bugbounty-skillpack-nol (konsep Aldapratama17 MIT, clean-room), hexbrain-history-intel (konsep HexBrain, repo tanpa LICENSE — jangan copy kode), strix-vuln-playbooks (konsep Strix Apache-2.0, atribusi di file asli), bug-bounty-playbook (playbook user 23 Dec + addendum 27 Dec parafrase), vivek-asset-first-bounty (metode Vivek via B612, parafrase). File ini router + gate, BUKAN salinan isi skill lain; baca skill lane aslinya sebelum memakai wording/payload-nya."
license_note: "Original compilation/router. Upstream notices live in the lane files; preserve them when redistributing. No CC-BY-SA report-writing text, no HexBrain code, no verbatim payloads in this file."
---

# SSSS+ Bounty Master Router

Satu skill untuk memulai, memilih lane, membuktikan, dan menutup
sesi hunt. **SSSS+ bukan izin menyerang** — ini urutan kerja agar
tidak membakar uang, identitas, kuota, slot, atau scope.

```
S1 Scope-lock      → policy resmi dibaca, aset/metode diklasifikasi
S2 Sejarah         → history-check + anti-duplikat sebelum sentuh target
S3 Surface         → mapping fitur/role/API, maks 3 fitur + 3 class/sesi
S4 Serangan        → satu-akun dulu, bukti state persisten, own accounts
S5 Saring          → falsifikasi 3 argumen juri, kill criteria, EV
+  Submit-held     → draft siap, re-verify, submit hanya atas gas user
```

## Authority order (non-negotiable)

1. **Scope + rules resmi program** — menang mutlak atas semua skill.
2. **SSS+ Elite + SOUL.md** (termasuk Multi-Chain Audit Gate Web3).
3. **Gate user** (ekonomi, ambang, kuota — di bawah).
4. **Skill lane** yang dirutekan file ini.
5. Intel eksternal (HexBrain/Strix/OSM/skillpack) = referensi saja.

Konflik = yang lebih tinggi menang. Skill mana pun yang menyuruh
scanner/brute/DoS/Docker/Strix-CLI/OSM-yolo **kalah** dari policy
program dan dari larangan user (30 Dec 2026: hindari `*-with-strix`,
Docker tidak dipakai; OSM skip install/run — request brutal).

## Gate user (selalu aktif)

- **Gratis saja:** $0 entry, tanpa deposit/stake/burn/kartu/CVV/
  paid subscription untuk "free" pass. Sulit/bayar/ribet → pindah,
  catat skip.
- **Skor ≥3** untuk lapor/eksekusi kandidat sweep (1–10: peluang
  finding × bukti payout × peluang hadiah × nilai vs persaingan
  vs sisa waktu). `NO_FINDING` tuntas = skor 0.
- **Ambang class:** IDOR/BOLA/ATO dengan reward **<$500 skip**
  ("rugi daftarnya"). **Solidity <$500 tetap gas.**
- **Fokus RCE/critical:** SSTI, command injection, deserialization,
  upload bypass, SSRF-to-internal, auth bypass, chain ke RCE.
  XSS/info receh hanya bila chain ke dampak uang/ATO.
- **Payout terbukti/jelas**, direct/self-hosted diprioritaskan,
  tanpa syarat inti X. Nominal gelap + payout tak terbukti = skip
  kecuali user gas target bernama.
- **Kuota dilindungi:** HackerOne <hackerone-handle> (quota 3, maks 1 submit
  lalu tunggu triage), Intigriti sisa 1 slot (hanya finding kuat
  terverifikasi). Jangan bakar untuk teori.
- **Identitas dilindungi:** jangan bakar KYC/identitas terverifikasi
  untuk program spekulatif; staging/test identity dulu.
- **Draft-only:** finding berhenti di draft; submit hanya gas
  eksplisit user untuk laporan itu. Klarifikasi jalan paralel,
  tidak menunda test in-scope ("lsg gas aja dulu, ketemu bug
  langsung kirim, klarifikasi paralel").
- **Rekomendasi wajib:** setiap hasil cek/audit ditutup
  **LANJUT / LANJUT selektif / SKIP** + alasan satu baris.
- **Label jujur:** `CONFIRMED` / `INCOMPLETE` / `BLOCKED` /
  `NO_FINDING` / `INFORMATIVE`. Auth-wall/sandbox/belum tuntas
  **bukan** `NO_FINDING`. Cash $0 disebut apa adanya.

## S1 — Scope-lock (sebelum network apa pun)

Baca policy resmi (bukan aggregator): aset in/out, metode
ALLOW/BLOCK/CLARIFY, rate limit, scanner/AI rules, akun uji,
reward table, payout method/KYC, safe harbor, known issues.
Klasifikasi tiap aset+metode: `ALLOWED` / `CONDITIONAL` /
`BLOCKED` / `OUT_OF_SCOPE`. Wildcard ≠ apex. Testnet/mirror/
subdomain tak terdaftar = OOS sampai tertulis sebaliknya.
Rate cap program = hard cap; tanpa cap tertulis pakai manual
lambat (≤5 req/s, biasanya jauh di bawah). Tidak ada policy
jelas = cek policy saja, jangan test.

Skill: `bug_bounty_target_preflight`, `recon-scope-triage`,
`bounty-program-depth`, `bugbounty-skillpack-nol` (rules of
engagement: payment/KYC guard, submission hold, hygiene).

## S2 — Sejarah + anti-duplikat

Sebelum hunt: program ini sudah bayar class apa, class apa jenuh,
fitur apa jarang disentuh, known-issue/duplicate risk apa.
Urutan intel: `hexbrain-history-intel` (hosted connector hemat:
90/menit, 200/hari; `get_program_history` → `get_attack_surface`
→ `plan_tests` → playbook → payload/bypass kategori → CVE
setelah stack+versi → `search_reports` gerbang terakhir),
fallback disclosed reports publik. Cek ledger lokal:
`~/MEMORY.md`, `~/memory/topics/hunt-history-closed.md`,
`bounty-reports-awaiting.md`, notes target. Lane orang lain /
target parkir / pola ditolak = jangan ulang tanpa delta nyata
(commit/rilis/scope/reward berubah).

Verdict S2: **LANJUT** (celah sejarah jelas) / **LANJUT selektif**
(satu fitur/class) / **SKIP** (jenuh, nominal gelap, akses ribet).

## S3 — Surface-mapping (maks 3 fitur, 3 class per sesi)

Pilih **satu aset bernilai tertinggi**, grind dalam 4–5 ronde
(`vivek-asset-first-bounty`), bukan hopping program. Mapping:
auth lifecycle, roles matrix, tenant/org boundary, API versioning,
hidden JS routes, object ID di URL/body, fitur fresh (export,
invoice, presigned, bulk, webhook, import, template, AI tool).
Fitur baru = tanah belum disapu; fitur lama BOLA dianggap jenuh.

Router mapping:
- Web manual: `web-app-penetration-testing`, `bb-methodology`,
  `bug-bounty`, `pentest-checklist`, `web-security-testing`
- API: `api-security-testing`, `api-sec`, `api-recon-and-docs`,
  `conducting-api-security-testing`
- Recon pasif: `recon`, `web2-recon`, `recon-and-methodology`,
  `hidden-asset-recon`, `github-recon`, `api-fuzzing-bug-bounty`
  (fuzz hanya bila policy ALLOW + rate cap)
- JS intel: `jsmax` · GraphQL: `hunt-graphql`, `graphql-audit`,
  `graphql-and-hidden-parameters`, `hunt-fintech-graphql`
- Kategori: `owasp-top-10-testing` (router dampak uang, bukan
  checklist report), `owasp-top-10`
- Code: `find-security-vulnerabilities-in-code`, `bug-hunter`

Tulis hipotesis per fitur: class, prasyarat, bukti kena, kill
criteria. Hipotesis tanpa bukti kena yang bisa diamati = buang.

## S4 — Serangan terarah (satu-akun dulu)

Urutan baku user (27 Dec 2026), bukti tuntas satu akun sebelum
BOLA dua akun:

1. **Parameter tampering** saldo/plan/kupon/checkout/quota
2. **Mass assignment** role/verified/quota/plan
3. **Auth flaws akun sendiri** (reset reuse/expiry, OTP rate
   terukur, ganti email tanpa password/konfirmasi)
4. **Stored XSS fitur fresh** (marker aman, stop-at-proof)
5. **BOLA hanya fitur baru** (export/invoice/presigned/bulk),
   dua akun sendiri, differential bersih

Pengecualian: user mengarahkan differential dua akun untuk target
tertentu → jalankan itu. **Bukti kena = state berubah persisten**
setelah refresh/relogin dan bisa dipakai. Respons 200, field
diabaikan, server recalculation, state rollback = **kill**.

### Router class → skill lane (baca file aslinya dulu)

| Class / surface | Lane utama | Pendamping |
|---|---|---|
| RCE / command / SSTI | `hunt-rce`, `strix-vuln-playbooks` | `cmdi-command-injection`, `arbitrary-write-to-rce`, `hunt-ssti`, `ssti-server-side-template-injection`, `exploiting-template-injection-vulnerabilities` |
| Upload / file | `hunt-file-upload`, `file-uploads` | `upload-insecure-files`, `hunt-source-leak`, `file-access-vuln` |
| Deserialization / XXE | `hunt-deserialization`, `deserialization-insecure` | `exploiting-insecure-deserialization`, `hunt-xxe`, `xxe-xml-external-entity` |
| SSRF | `hunt-ssrf`, `ssrf-server-side-request-forgery` | `performing-blind-ssrf-exploitation` — callback receiver sendiri saja; **jangan** metadata/localhost/private endpoint, termasuk encoding alternatif |
| SQLi / NoSQLi | `hunt-sqli`, `sqli-sql-injection` | `sql-injection-testing`, `hunt-nosqli`, `nosql-injection` — bukti minimal, jangan dump data orang |
| IDOR/BOLA/BFLA | `hunt-idor`, `api-authorization-and-bola` | `idor-testing`, `exploiting-idor-vulnerabilities`, `testing-for-broken-access-control`, `detecting-broken-object-property-level-authorization` — ambang ≥$500 |
| Auth / JWT / OAuth | `auth-sec`, `hunt-auth-bypass` | `api-auth-and-jwt-abuse`, `jwt-oauth-token-attacks`, `hunt-oauth`, `oauth-oidc-misconfiguration`, `broken-authentication`, `authbypass-authentication-flaws`, `401-403-bypass-techniques` |
| Race / business logic | `hunt-race-condition`, `business-logic-vuln` | `exploiting-race-condition-vulnerabilities`, `hunt-business-logic`, `testing-for-business-logic-vulnerabilities` |
| XSS / injection markup | `hunt-xss`, `xss-cross-site-scripting` | `hunt-html-injection`, `csv-formula-injection`, `crlf-injection` — payload user jangan dieksekusi |
| GraphQL | `hunt-graphql`, `graphql-audit` | `performing-graphql-security-assessment` |
| CI/CD / supply chain | `hunt-cicd`, `cicd-security` | `supply-chain-attack-recon` |
| AI / LLM / agent / MCP | `hunt-llm-ai`, `llm-redteam` | `agentic-app-audit`, `mcp-server-audit`, `auditing-mcp-servers-for-tool-poisoning`, `llm-prompt-injection` |
| Mobile | `mobile-pentest`, `android-pentesting-tricks` | `ios-pentesting-tricks` |
| Cloud / misconfig | `cloud-pentest`, `misconfig-chain` | `auditing-aws-s3-bucket-permissions` (akun sendiri) |
| Blind / OOB | `argus` | callback sendiri, marker unik, stop-at-proof |
| Arsenal kategori | `security-arsenal`, `hidden-bounty-techniques` | kategori saja; payload verbatim hanya in-scope + policy ALLOW |
| Chaining | `bug-chaining`, `bug-chaining-mindset`, `omni-killchain` | low+low → dampak uang sebelum submit |

Maks **3 class/sesi**. Class di luar hipotesis S3 = sesi berikutnya,
bukan melebar di tengah jalan.

### Web3 lane (kunci 1 ekosistem/sesi)

SOUL.md Bagian 5 menang: invariant dana dulu (3–5), kill-switch
(privileged role, dust 1–10 wei, misconfig deploy, soft guardrail
oracle/rate/pause — cooldown larangan lapor guardrail 10 target),
verifikasi runtime asli (Foundry fork fresh EOA / LiteSVM /
bitcoind regtest), **dilarang** simulasi Python/TS saja,
`vm.prank` privileged, `vm.store` target, ubah kode target.
Untung bersih setelah fee/slippage/flash-loan atau buang.
Lane: `web3-audit`, `smart-contract-vulnerabilities`,
`smart-contract-economic-audit`, `defi-attack-patterns`,
`analyzing-ethereum-smart-contract-vulnerabilities`,
`auditing-foundry-smart-contract-security`, `meme-coin-audit`.
Solidity <$500 tetap gas; testnet OOS bila policy bilang begitu —
fork dulu, jangan tiba-tiba connect wallet mainnet.

## S5 — Saring: falsifikasi sebelum draft

Label naik tangga: `HIPOTESIS → LEAD → TERBUKTI → DRAFT_HELD`.
Naik hanya dengan bukti:

- Repro manual **2–3x sesi bersih**, differential (akun/role/
  state pembanding), state persisten, dampak uang/data/akses
  terukur — bukan banner scanner, header hilang, teori.
- **3 argumen juri terkuat** untuk menjatuhkan ke
  Invalid/Duplicate/Informational (desain sengaja? known issue?
  butuh privileged/user interaction? dampak cuma diri sendiri?
  nominal di bawah ambang?). Satu argumen masih kuat → **buang**
  atau pivot varian, jangan draft.
- EV check: peluang valid% × paid% × nominal vs waktu + kuota/
  slot yang dibakar. Kuota HackerOne/slot Intigriti hanya untuk
  EV tinggi terverifikasi.
- Variant analysis: pola sama di fitur/endpoint saudara sebelum
  tutup ronde; deployed-vs-repo check untuk code audit.
- WSTG/coverage ledger: catat yang sudah dites bersih agar ronde
  berikutnya tidak mengulang.

Skill: `triage-validation`, `bug-bounty-playbook` (§10 falsifikasi
6-gate REJECT/HOLD/PASS, authorization-oracle, EV), `bug-hunter`
(Hunter/Skeptic/Referee).

### Kill criteria (buang seketika)

Butuh role istimewa · hanya diri sendiri/self-XSS · dust tanpa
pengulangan untung bersih · revert tanpa kunci dana orang ·
soft guardrail tanpa kehilangan dana langsung · scanner-only
tanpa validasi manual · IDOR/BOLA/ATO <$500 · nominal gelap +
payout tak terbukti · akses butuh kartu/deposit/KYC spekulatif ·
sudah known-issue/duplicate/lane orang · policy melarang metode.

## + Submit-held

Draft per field form program (judul dampak, aset, prasyarat,
langkah repro minimal, bukti state, dampak, patch minimal) —
orisinal, jangan tempel teks CC-BY-SA. Finding held **wajib
re-verify** sebelum submit (state masih hidup? scope berubah?).
Submit hanya atas gas user; maks 1 report HackerOne lalu tunggu
triage. Sesudah submit: catat ID/tanggal/status, jangan duplikat,
follow-up hanya bila diminta payout address/klarifikasi.
Skill: `report-writing`, `bugcrowd-reporting`, `redteam-report-template`
(format saja; isi tetap bukti sendiri).

## Tool & model routing (hemat, aman)

- Manual + custom validation script akun sendiri > scanner.
  Scanner (nuclei/katana/httpx/subfinder) hanya in-scope +
  policy ALLOW + rate cap tertulis (`httpx -rl 10 -t 5` maks,
  program bisa lebih ketat). OSM/Strix CLI/Docker: **skip**
  kecuali user gas eksplisit + audit statis + lab lokal.
- OpenCode/model eksternal (TokenLab AMD, CodeRouter) hanya task
  bounty resmi in-scope, hemat token, sedikit tools di awal,
  key via Secure Vault/proxy surrogate — jangan ekspos key,
  jangan kirim PoC rahasia/data target sensitif ke model gratis
  yang bisa menyimpan/melatih.
- Password/key/token/code/cookie/seed: Secure Vault/manual
  browser, jangan chat/screenshot/log. Minta password wajib
  sebut username/email persis.
- Cleanup tiap ronde: hapus marker/objek uji, revoke key/token
  uji, tutup tab tak terpakai, catat yang tidak bisa dihapus.

## Ledger & penutup sesi

Notes target `~/workspace/hunt-sweep/<target>/notes.md` +
update `~/MEMORY.md` format:
`[YYYY-MM-DD] | [TARGET] | [SKOR] | [STATUS] | [CATATAN]`.
Catat: scope lock, history verdict, fitur/class dites, bukti/kill,
finding held, cleanup, next delta trigger. Kandidat gugur masuk
anti-duplikat agar tidak di-sweep ulang.

Penutup wajib ke user (singkat, Indonesia, uang dulu):
skor, status cakupan, finding/cash apa adanya, **rekomendasi
LANJUT/SKIP**. Silent bila sweep nihil ≥3 dan tidak ada blocker.

## Checklist verifikasi SSSS+

- [ ] S1 policy resmi dibaca, aset/metode terklasifikasi, rate cap dicatat
- [ ] S2 history + anti-duplikat + lane dicek, verdict LANJUT/SKIP
- [ ] S3 maks 3 fitur + 3 class, hipotesis + bukti kena + kill tertulis
- [ ] S4 satu-akun dulu, own accounts, state persisten, cleanup
- [ ] S5 repro 2–3x, differential, 3 argumen juri, EV vs kuota
- [ ] + draft held re-verified, submit hanya gas user
- [ ] Ledger + rekomendasi LANJUT/SKIP terkirim
