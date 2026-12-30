---
name: bugbounty-skillpack-nol
description: "Master clean-room bug-bounty skillpack versi NOL, dibuat 30 Dec 2026 setelah mempelajari Aldapratama17/bugbounty-skillpack (MIT, 14 skill + RULES.md; turunan awarexone/Agentic-Bug-Hunter MIT dan trailofbits/skills CC-BY-SA-4.0 untuk report-writing — teks/payload mereka TIDAK disalin, hanya konsep). Satu pintu masuk: rules of engagement (payment guard, KYC guard, submission hold, verification-before-claim, autonomous rotation, credential/testing hygiene) + router ke 14 lane (methodology, recon, vuln classes, chaining, triage, report, argus-style blind/OOB, JS intel, LLM redteam, MCP audit, agentic audit, GraphQL, CI/CD, payload arsenal) yang sudah terpasang lokal, disatukan dengan SSS+ Elite, bug-bounty-playbook, hexbrain-history-intel, strix-vuln-playbooks, ambang user (IDOR/BOLA/ATO <$500 skip, Solidity <$500 gas, fokus RCE), proteksi kuota HackerOne <hackerone-handle> + slot Intigriti terakhir, dan rekomendasi LANJUT/SKIP wajib. Use at session start, target switch, or when lost. Subordinate to official program scope/rules; own test accounts only; draft-only until user gases submit."
sources: "Concept study 30 Dec 2026: https://github.com/Aldapratama17/bugbounty-skillpack (README + RULES.md read publicly; no clone/install/run, no skill text or payload copied). Upstream attribution: Aldapratama17 (MIT); awarexone/Agentic-Bug-Hunter (MIT); trailofbits/skills report-writing (CC-BY-SA-4.0 — share-alike applies to THAT material, which is not reproduced here)."
license_note: "Clean-room original. If redistributing concepts derived from the MIT pack, preserve MIT notice. Do not paste CC-BY-SA report-writing text into this file without share-alike compliance."
---

# Bug Bounty Skillpack — Versi NOL (Master)

Satu skill untuk memulai, memilih lane, membuktikan, dan menutup
sesi hunt tanpa membakar uang, identitas, kuota, atau scope.
Konsep pack aslinya — rules of engagement di depan, skill spesialis
di belakang — ditulis ulang dengan gate kita sendiri. Isi lane
detail tetap di skill lokal masing-masing; file ini router +
guardrail, bukan duplikat 14 skill.

## Authority order (non-negotiable)

1. **Scope & aturan resmi program menang mutlak.** Asset, teknik,
   scanner, rate limit, header identifikasi, larangan AI/automasi:
   semua dari policy program. Di luar scope = tidak disentuh,
   termasuk third-party yang cuma dipakai target. Permission tidak
   jelas = klarifikasi paralel, test hanya yang jelas ALLOW.
2. **SSS+ Elite + SOUL.md** gate utama: ALLOW/BLOCK/CLARIFY sebelum
   active testing, anti-duplikat dulu baru kerja, akun test sendiri
   + data sintetis, stop-at-proof, label coverage jujur
   (`CONFIRMED`/`INCOMPLETE`/`BLOCKED`/`NO_FINDING` —
   INCOMPLETE/BLOCKED jangan dilabeli NO_FINDING).
3. **bug-bounty-playbook** (Bagian 1–10) untuk eksekusi + falsifikasi.
4. **hexbrain-history-intel** sebelum hunt/submit: sejarah program,
   class jenuh, anti-duplikat sebelum bakar kuota/slot.
5. **strix-vuln-playbooks** untuk metodologi per class (maks 3/sesi).
6. Skill ini terakhir: urutan sesi + router lane.

Hard bans selalu: metadata/localhost/private internal endpoint
(encoding apa pun), data user lain, DoS/beban tinggi, brute-force,
destruktif di akun/produksi orang lain, eksekusi payload pihak
ketiga, submit tanpa gas user untuk laporan itu.

## Rules of engagement (gate sebelum lane apa pun)

### 1. Authorized only
- Hanya asset eksplisit in-scope, di bawah safe harbor/ROE program.
- Wildcard bukan apex; subdomain dataset/historis bukan bukti
  in-scope hari ini. Verifikasi host satu-satu sebelum request aktif.
- Social engineering hanya bila policy eksplisit mengizinkan
  (default: tidak).

### 2. Payment guard
- **Tidak pernah** deposit, stake/burn, subscription, kartu/CVV,
  atau bayar fee untuk membuka target/trial/submit. Mentok bayar =
  STOP, catat skip, pindah. User: "gas yg gratis aja."
- Gate di tier berbayar adalah desain produk, bukan vuln — kecuali
  bypass-nya terbukti mengubah state plan/quota persisten di akun
  sendiri (itu parameter tampering, lane 1 di bawah).
- Credits trial/bonus bukan payout. Cash terkonfirmasi satu-satunya
  skor; jangan mempermanis nol.

### 3. KYC / identity guard
- Jangan submit dokumen identitas/selfie/proof-of-address sebagai
  bagian testing atau signup. Mentok KYC di awal = dokumentasikan
  wall, parkir/skip.
- Identitas terverifikasi user adalah aset langka: jangan bakar di
  program spekulatif. KYC saat payout = keputusan + tangan user,
  setelah finding accepted, bukan sebelum.
- Password/key/token/code/cookie/seed tidak lewat chat, tidak di
  screenshot, tidak dicatat nilainya. Secure Vault / manual browser.
  Minta password wajib sebut username/email persis.

### 4. Submission hold (draft-only)
- Finding terverifikasi ditulis paste-ready per field form, lalu
  **HELD**. Submit/email/post hanya setelah user gas laporan itu.
- Finding held membusuk: sebelum filing, re-run PoC dan cek apakah
  kode/scope berubah. Scope berubah = verdict ulang.
- Kuota adalah uang: HackerOne <hackerone-handle> maks 1 report berkualitas
  dulu lalu tunggu triage; slot Intigriti terakhir hanya finding
  kuat terverifikasi. Ragu = jangan bakar.

### 5. Verification before claim
- Label jujur: `HIPOTESIS` / `NEEDS-EVIDENCE` / `BLOCKED` /
  `TERBUKTI`. Hanya TERBUKTI boleh disebut finding.
- Repro manual 2–3x sesi/akun bersih. Bukti kena = state berubah
  persisten setelah refresh/relogin dan bisa dipakai; respons 200,
  field diabaikan, server recalculation, rollback = kill.
- Differential wajib: anon vs auth, low vs high, akun A vs akun B
  sendiri. Lolos di satu identitas saja biasanya boundary sah.
- Klaim tanpa request/response persis yang bisa diulang = bukan
  klaim. Output scanner/LLM mentah tidak pernah jadi laporan.

### 6. Autonomous rotation
- Blocker butuh manusia (OTP, captcha, phone, klik dashboard,
  wallet sign) = dokumentasikan, rotasi ke lane/target lain,
  jangan idle dan jangan loop. Cap retry login/challenge: 2x gagal
  = stop, parkir, jadwalkan/delegasikan.
- Sulit/bayar/ribet = pindah cepat + catat anti-duplikat supaya
  tidak di-sweep ulang tanpa delta.

### 7. Credential & testing hygiene
- Credential program hanya di Secure Vault / env chmod-600 lokal,
  tidak di-echo ke log/chat/screenshot. Utamakan credential yang
  bisa di-revoke (API key) daripada password.
- Tutup ronde = revoke token/key/test object yang dibuat, hapus
  marker, catat revocation di notes target. Key yang sempat
  terlihat di screenshot = rotate, jangan tunggu.
- Rate limit + header identifikasi policy adalah hard cap.
  Scanner/automasi hanya bila policy ALLOW eksplisit; default
  manual terukur.
- Tampering money-flow hanya akun sendiri, nominal minimal;
  indikasi sukses = STOP + dokumentasikan, jangan diulang/cash out.
- Write-authz ke objek orang lain: pakai tes no-mutation
  (baca/validasi penolakan), bukan DELETE/rotate beneran.

## Gate ekonomi (sebelum effort)

Skor peluang 1–10: payout terbukti/jelas, nominal vs persaingan,
sisa waktu, akses gratis, duplikat/jenuh. Lapor/eksekusi kandidat
sweep hanya **≥3**; target yang user namai tetap dieksekusi setelah
eligibility/payout/akses diverifikasi, skor berapa pun.

- Payout tidak diterbitkan/diskresi total + proof belum ketemu =
  skor turun keras; nominal gelap bukan hadiah besar.
- **IDOR/BOLA/ATO dengan reward <$500 = skip** (rugi daftarnya).
  Pengecualian: **audit smart contract Solidity <$500 tetap gas.**
- Fokus kelas: **RCE/critical dulu** (SSTI, command injection,
  deserialization, upload bypass, SSRF berdampak eksekusi, auth
  bypass, chain ke RCE), bukan XSS/info-disclosure receh.
- EV sebelum bakar kuota: peluang valid × peluang dibayar × nominal
  vs biaya waktu/kuota/slot. Satu program bayaran layak, satu asset,
  gali dalam beberapa ronde sebelum dinyatakan kering.

## Alur sesi (urutan baku)

1. **Scope lock** — policy resmi dibaca penuh termasuk exclusions,
   known issues, larangan scanner/AI, rate limit, reward table.
   Tulis ALLOW/BLOCK/CLARIFY per teknik yang direncanakan.
2. **History-check** — `hexbrain-history-intel`: class yang sudah
   dibayar/jenuh, fitur jarang disentuh, verdict
   LANJUT / LANJUT SELEKTIF / SKIP sebelum signup apa pun.
3. **Mapping** — fitur, role matrix, auth lifecycle, object ID,
   endpoint di balik UI, JS routes. Maks 3 fitur/sesi.
4. **Satu akun dulu, bukti tuntas** (urutan user 27 Dec 2026):
   1. parameter tampering saldo/plan/kupon/checkout;
   2. mass assignment role/verified/quota;
   3. auth flaws akun sendiri (reset reuse/expiry, OTP rate-limit
      terukur, ganti email tanpa password/konfirmasi);
   4. stored XSS fitur fresh;
   5. BOLA hanya fitur baru (export/invoice/presigned/bulk) —
      BOLA fitur lama dianggap sudah disapu, bukan langkah pertama.
   Pengecualian: user eksplisit minta differential dua akun untuk
   target itu, atau class-nya memang butuh dua identitas.
5. **Chain** — finding low/medium jangan langsung dibuang/dilapor:
   cek rantai ke impact uang (priv-esc, ATO, fund loss, RCE).
   Chain yang butuh role istimewa/user lain yang tidak realistis =
   kill.
6. **Triage falsifikasi** — 3 argumen terkuat juri untuk
   Invalid/Duplicate/Informational; satu argumen masih kuat =
   buang/pivot. Cek known-issue, desain sengaja, duplicate historis.
7. **Draft held** — template di bawah, per field form.
8. **Tutup ronde** — cleanup/revoke, update notes + anti-duplikat,
   label coverage, rekomendasi eksplisit **LANJUT / SKIP**
   (wajib di setiap hasil cek/audit, tanpa ambigu).

## Router 14 lane (skill lokal yang sudah terpasang)

| Lane | Pakai saat | Skill lokal |
|---|---|---|
| Methodology | awal sesi / hilang arah | `bb-methodology` |
| Recon web2 | pipeline recon target baru | `web2-recon` |
| Vuln classes | hunt class spesifik (26 class) | `web2-vuln-classes` + `strix-vuln-playbooks` |
| Chaining | low/medium bisa naik critical | `bug-chaining` |
| Triage | sebelum nulis report apa pun | `triage-validation` |
| Report | finding TERBUKTI siap draft | `report-writing` (hati-hati lisensi, lihat bawah) |
| Blind/OOB | CORS/CRLF/NoSQLi/JWT/blind confirm | `argus` |
| JS intel | secret/route/impact dari JS | `jsmax` |
| LLM redteam | endpoint chat/agent LLM | `llm-redteam` |
| MCP audit | MCP server / tool config | `mcp-server-audit` |
| Agentic audit | AI agent terdeploy black-box | `agentic-app-audit` |
| GraphQL | endpoint GraphQL | `graphql-audit` |
| CI/CD | pipeline security | `cicd-security` |
| Payload arsenal | kategori payload/WAF bypass | `security-arsenal` (kategori saja, marker aman) |

Pendamping wajib: `bug-bounty-playbook` (eksekusi+falsifikasi),
`hexbrain-history-intel` (sejarah+anti-duplikat),
`api-security-testing`, `web-app-penetration-testing`,
`owasp-top-10-testing` (router impact), dan
`find-security-vulnerabilities-in-code` (audit kode invariant-first).
Web3/Solidity/Solana/BTC: SOUL.md Multi-Chain Audit Gate —
invariant dulu, verifikasi runtime asli (Foundry fork/LiteSVM/
regtest), kill privileged/dust/soft-guardrail, NO_FINDING itu sukses.

Catatan lane khusus:
- **Blind/OOB**: callback hanya ke receiver milik sendiri, hanya
  bila policy mengizinkan; stop-at-proof, jangan eksfiltrasi data.
- **JS intel**: secret yang ketemu di JS publik adalah lead, bukan
  finding, sampai impact-nya dibuktikan di akun sendiri tanpa
  memakai credential orang lain.
- **LLM/MCP/agentic**: pertanyaan intinya apakah input tak tepercaya
  bisa membuat agent menjalankan aksi tak disetujui, membocorkan
  secret, atau keluar scope. Tool-chain ke RCE = prioritas.
- **CI/CD**: hanya repo/pipeline in-scope; jangan trigger workflow
  destruktif/berbiaya di repo orang lain.
- **Payload**: pakai marker aman dan kategori bypass; jangan paste
  payload destruktif, jangan eksekusi payload dari pihak ketiga.

## Kill criteria (buang seketika)

- Butuh role istimewa, interaksi user lain yang tidak realistis,
  atau akses fisik/social engineering di luar policy.
- Impact hanya hygiene/best-practice/header/CORS tanpa rantai ke
  data/uang/akses. Self-XSS, rate-limit lunak, soft guardrail
  (oracle flag/flow control/pause) tanpa fund loss langsung.
- Selisih dust/rounding tanpa pengulangan berdampak bersih setelah
  fee/gas. State rollback / server recalculation.
- Class jenuh di program itu menurut history-check + tidak ada
  fitur fresh sebagai pintu masuk.
- Reward class di bawah ambang user, payout gelap tanpa proof,
  akses mentok bayar/KYC awal/sales-led tanpa jalur gratis.
- Satu argumen adversarial juri masih berdiri setelah falsifikasi.

## Template draft held (per field form)

```
Title: [Class] on [endpoint/fitur] allows [impact konkret]
Severity usulan + dasar (reward table program, bukan CVSS saja)
Scope: asset persis + baris policy yang mengizinkan teknik ini
Prasyarat: akun/role sendiri, tanpa role istimewa
Steps: 1..n deterministik, sesi bersih
Evidence: request/response bersih (secret/cookie diredaksi),
  state sebelum vs sesudah, hasil repro 2-3x, differential A/B
Impact: siapa kena, data/uang/akses apa, seberapa luas
Anti-duplikat: history-check verdict + kenapa bukan known-issue
Fix minimal: satu-dua kalimat arah perbaikan
Status: HELD — submit hanya atas gas user; re-verify sebelum filing
```

## Ledger notes target (wajib tiap ronde)

```
[YYYY-MM-DD] target | skor | CONFIRMED/INCOMPLETE/BLOCKED/NO_FINDING
scope ALLOW/BLOCK/CLARIFY | akun dipakai | fitur diuji (maks 3)
finding TERBUKTI / kandidat gugur + alasan kill
cleanup/revoke selesai? | cash $0 sampai payout terkonfirmasi
rekomendasi: LANJUT (langkah berikut persis) / SKIP (revisit delta apa)
```

## Lisensi & provenance

- Pack sumber `Aldapratama17/bugbounty-skillpack`: **MIT**
  (LICENSE di root, 1 commit, dibuat 29 Dec 2026, 28 stars saat
  dicek 30 Dec 2026). Boleh adaptasi dengan notice MIT dipertahankan.
- Turunannya: `awarexone/Agentic-Bug-Hunter` MIT;
  `trailofbits/skills` **CC-BY-SA-4.0** khusus `report-writing` —
  share-alike + atribusi wajib bila teksnya dipakai. File ini tidak
  memakai teks itu; template di atas orisinal.
- Risiko pack asli: `install.sh` menyalin skill ke direktori agent
  (Hermes/Claude) — jangan jalankan installer asing di VM utama
  tanpa audit; 14 lane-nya sudah ada lokal, install ulang hanya
  menimpa/duplikat. Payload nyata di skill arsenal = hanya untuk
  target authorized in-scope.
- Skill ini clean-room: konsep + guardrail ditulis ulang, disesuaikan
  SSS+/ambang user/kuota. Bukan salinan SKILL.md/RULES.md sumber.

## Checklist verifikasi sebelum bilang beres

- [ ] Scope lock tertulis, teknik ALLOW/BLOCK jelas
- [ ] History-check + anti-duplikat verdict ada
- [ ] Bukti state persisten + differential, repro 2–3x
- [ ] Falsifikasi 3 argumen juri dilewati
- [ ] Draft HELD per field, belum submit tanpa gas
- [ ] Cleanup/revoke marker, token, test object
- [ ] Label coverage jujur + rekomendasi LANJUT/SKIP eksplisit
- [ ] Cash disebut apa adanya ($0 sampai payout terkonfirmasi)
