---
name: hexbrain-history-intel
description: "Clean-room history-intelligence workflow for bug bounty, recreated from the HexBrain concept studied 30 Dec 2026 without copying any code from zWorldDz/hexbrainai (that repo has no LICENSE: do not clone, self-host, redistribute, or copy its code). Use before hunting or submitting to a program: lock official scope first, then history-check disclosed reports, map attack surface, plan tests per feature, pull a per-class testing playbook, look up payload/bypass categories, check CVEs only after the stack is known, and run an anti-duplicate verdict before burning submission quota. Works through the hosted HexBrain connector (custom.hexbrain, read-only, 90/min + 200/day) when available, with a public-sources fallback. Subordinate to official program scope/rules, SSS+ Elite gate, SOUL.md, and bug-bounty-playbook; own test accounts only; draft-only until user gases submit."
sources: concept study of https://github.com/zWorldDz/hexbrainai on 30 Dec 2026 (public README/structure only, no code copied); hosted connector doc ~/workspace/custom-connectors/custom.hexbrain/CONNECTOR.md
---

# HexBrain History Intel — Clean-Room Skill

Konsepnya sederhana: **jangan hunt buta, jangan submit duplikat.**
Sebelum menyentuh target, baca dulu sejarah programnya — apa yang
sudah pernah dibayar, class apa yang jenuh, fitur apa yang jarang
disentuh — lalu susun rencana test yang sempit dan bisa dibuktikan.
Skill ini adalah penulisan ulang konsep itu dengan kata-kata dan
alur sendiri. Tidak ada kode, teks, atau struktur file dari repo
`zWorldDz/hexbrainai` yang disalin; repo itu tanpa LICENSE, jadi
jangan clone/install/self-host/redistribusi kodenya. Yang dipakai
hanya layanan hosted-nya lewat konektor yang sudah terdaftar, atau
sumber publik disclosed bila konektor tidak tersedia.

## Authority order (non-negotiable)

1. **Scope & aturan resmi program menang mutlak.** Data historis
   (report disclosed, subdomain dataset, CVE, payload) bukan bukti
   in-scope. Host yang muncul di dataset bisa saja stale atau
   eksplisit out-of-scope hari ini. Teknik apa pun (scanner,
   payload class, bypass) hanya jalan bila policy program
   mengizinkannya (ALLOW); bila dilarang, BLOCK untuk target itu.
2. **SSS+ Elite gate** tetap gate utama: keputusan
   ALLOW/BLOCK/CLARIFY sebelum active testing, anti-duplikat dulu
   baru kerja, akun test sendiri/data sintetis, rate-limit
   terukur, stop-at-proof, status
   CONFIRMED/INCOMPLETE/BLOCKED/NO_FINDING (INCOMPLETE/BLOCKED
   jangan dilabeli NO_FINDING).
3. **bug-bounty-playbook** mengatur eksekusi test dan drafting;
   skill ini hanya mengatur fase intel sebelum dan sesudah test.
   Bila bentrok, playbook + scope resmi menang.
4. **Draft-only:** finding berhenti di draft sampai user memberi
   gas eksplisit untuk submit laporan itu.
5. Batasan keras: tanpa DoS/beban tinggi, tanpa brute-force,
   tanpa aset out-of-scope/data user lain, tanpa fetch
   metadata/localhost/private internal endpoint, tanpa
   mengeksekusi payload milik orang lain. Uji hanya akun sendiri.

## Kapan dipakai / kapan tidak

Pakai saat:

- Baru mau hunt program yang punya sejarah disclosed (terutama
  HackerOne), sebelum signup/trial dibakar.
- Mau memilih fitur/class dengan EV terbaik, bukan yang paling
  ramai dilaporkan orang.
- Sudah punya kandidat finding dan mau verdict anti-duplikat
  sebelum submit — apalagi bila quota/slot terbatas (mis. quota
  HackerOne <hackerone-handle>, slot Intigriti terakhir).
- Stack target sudah diketahui dan mau cek CVE yang relevan.

Jangan pakai sebagai:

- Pengganti membaca policy resmi. History tidak pernah
  meng-override scope, reward table, atau larangan teknik.
- Scanner. Skill ini read-only intel; tidak ada request aktif ke
  target dari fase ini.
- Bukti payout saat ini. Nominal historis menunjukkan program
  pernah membayar, bukan jaminan nominal/eligibility hari ini.
- Alasan menunda. Bila program baru tanpa sejarah disclosed,
  catat `NO_HISTORY` dan lanjut ke mapping manual; jangan
  mengarang sejarah.

## Sumber data & ekonomi kuota

Jalur utama: konektor hosted `custom.hexbrain`
(`~/workspace/custom-connectors/custom.hexbrain/CONNECTOR.md`,
helper `bin/client.py`, 11 tool read-only). Baca doc konektor dan
skema tiap tool (`list-tools`) sebelum memanggil; tulis argumen
sebagai satu objek JSON di file workspace; jangan pernah taruh
key/token/password/cookie di argumen, perintah, atau log.

Limit hosted: **90/menit, 200/hari per akun.** Kuota itu aset:
belanjakan untuk keputusan yang melindungi quota submit, bukan
untuk browsing. Aturan hemat:

- Satu program = satu sesi intel terencana. Tulis pertanyaan
  dulu, baru panggil tool; jangan panggil berurutan tanpa
  membaca hasil sebelumnya.
- Urutan panggilan baku (berhenti lebih awal bila verdict sudah
  jelas): `get_program_history` → `get_attack_surface` →
  `plan_tests` (per fitur terpilih) → `get_testing_playbook`
  (per class terpilih) → `find_payloads`/`find_bypasses` (hanya
  bila class sudah dipilih) → `find_cves`/`get_cve` (hanya
  setelah stack diketahui) → `search_reports`/`get_report`
  (anti-duplikat kandidat).
- `list_classes` hanya untuk orientasi taksonomi di awal sesi,
  bukan per target.
- Cache hasil sesi ke `notes.md` folder target
  (`~/workspace/hunt-sweep/<slug>/notes.md`): tanggal, query,
  ringkasan 3–5 baris per panggilan. Sesi berikutnya baca cache
  dulu; panggil ulang hanya untuk delta (program berubah,
  kandidat baru, class baru).
- Bila kena 401/403: cek helper/header/host terdaftar dulu
  sesuai doc konektor; reconnect hanya bila request yang
  membawa kredensial tetap ditolak. Jangan loop retry.

Fallback tanpa konektor (kuota habis/konektor mati): pakai
sumber publik disclosed yang sah — halaman disclosed resmi
platform, write-up publik peneliti, changelog/security advisory
vendor, dataset publik berlisensi terbuka — dengan alur dan
template output yang sama. Catat sumber + tanggal akses di
notes. Jangan scrape melawan ToS/robots, jangan login ke akun
orang, jangan ambil report privat/belum disclosed.

Bias data yang wajib diingat: korpus disclosed hanya berisi yang
sudah ketahuan dan dibuka. Class yang sepi bisa berarti peluang
— atau bisa berarti tidak dibayar/ditolak diam-diam. Report
privat, duplikat yang tidak dibuka, dan program non-HackerOne
tidak terlihat. Perlakukan sejarah sebagai prior, bukan peta
lengkap.

## Alur kerja

### 0. Kunci scope dulu (sebelum intel apa pun)

Dari halaman resmi program, catat: aset in-scope persis,
out-of-scope eksplisit, teknik terlarang (scanner/otomasi/SSRF
internal/dsb.), reward per severity, syarat akun test, payout
route + KYC, dan apakah IDOR/BOLA/ATO lolos ambang user
(≥$500; di bawah itu skip, kecuali audit smart contract
Solidity yang tetap digas). Bila scope belum jelas, status
`CLARIFY` — intel boleh jalan read-only, active testing tidak.

Output langkah ini: blok `SCOPE LOCK` di notes (lihat template).

### 1. History-check program

Pertanyaan yang harus terjawab:

- Class/weakness apa yang paling sering dibayar di program ini,
  dan berapa kisaran nominal historisnya?
- Class apa yang jenuh (banyak report mirip) sehingga risiko
  duplikat tinggi?
- Fitur/area apa yang jarang muncul di report — celah perhatian
  atau area memang tidak dibayar?
- Seberapa baru report terakhir? Program masih aktif membayar
  atau sejarahnya basi?
- Ada pola penolakan/known-issue yang terlihat dari report
  disclosed (mis. self-XSS, rate-limit, by-design)?

Verdict langkah ini salah satu: `LANJUT` (ada class/fitur
dengan EV masuk akal), `LANJUT SELEKTIF` (hanya class/fitur
tertentu), atau `SKIP` (jenuh, nominal historis di bawah
ambang, atau pola penolakan menelan angle yang direncanakan).
Selalu sertakan rekomendasi lanjut/skip — jangan ambigu.

### 2. Attack surface dari sejarah + scope

Gabungkan tiga lapis, dan labeli asal tiap item:

- **Resmi:** aset dari scope lock langkah 0. Hanya ini yang
  boleh dites.
- **Historis:** fitur/endpoint/class yang muncul di report
  disclosed. Ini petunjuk prioritas, bukan izin.
- **Dataset:** subdomain/host dari dataset publik. Anggap
  stale sampai diverifikasi masuk scope resmi; jangan probe
  host yang belum terkonfirmasi in-scope.

Hasilnya daftar permukaan terurut prioritas: fitur fresh/baru
berubah dulu, lalu fitur bernilai finansial/identitas (billing,
export, invite, sharing, API key, webhook, upload), lalu
sisanya. Tandai permukaan yang butuh akun sendiri vs unauth.

### 3. Plan tests per fitur

Untuk tiap fitur terpilih (maksimal 3 fitur per sesi agar
dalam, bukan lebar), tulis rencana test sebelum menyentuh
target:

- Hipotesis bug + invariant yang dilanggar bila benar.
- Akun/data yang dibutuhkan (satu akun dulu; dua akun hanya
  bila differential memang perlu dan scope mengizinkan).
- Urutan bukti satu-akun user tetap berlaku: (1) parameter
  tampering saldo/plan/kupon/checkout, (2) mass assignment
  role/verified/quota, (3) auth flaws akun sendiri, (4) stored
  XSS fitur fresh, (5) BOLA hanya fitur baru
  (export/invoice/presigned/bulk). Bukti kena = state berubah
  persisten setelah refresh/relogin dan bisa dipakai, bukan
  respons 200.
- Kill criteria: hasil apa yang membunuh hipotesis (server
  recalculation, field diabaikan, state rollback, by-design
  terdokumentasi) sehingga berhenti tanpa memaksa finding.
- Estimasi severity realistis vs reward table + ambang user.

Rencana yang tidak punya kill criteria belum siap dieksekusi.

### 4. Playbook per class

Untuk class terpilih, ambil pola pengujian dari sejarah:
prasyarat yang biasanya dibutuhkan report sukses, titik
validasi yang sering lupa dicek developer, dan bentuk bukti
yang diterima triager program itu. Terjemahkan jadi checklist
manual singkat (5–10 langkah) yang sesuai scope lock. Buang
langkah yang melanggar policy (scanner, volume, internal
endpoint) walau playbook generik menyarankannya.

Fokus RCE user: prioritaskan class RCE/SSTI/command
injection/deserialization/upload-bypass/SSRF berdampak
eksekusi/auth bypass berantai ke RCE bila permukaan mendukung.
XSS/info-disclosure receh hanya bila berantai ke dampak nyata
atau reward-nya lolos ambang.

### 5. Payload & bypass categories

Payload dicari terakhir, setelah class + fitur + hipotesis
terkunci — bukan untuk ditembakkan membabi buta.

- Ambil kategori tekniknya (encoding, konteks render, filter
  yang biasa lolos), bukan menyalin payload orang mentah-mentah
  untuk dieksekusi. Payload dari write-up orang lain tidak
  dieksekusi apa adanya; bangun marker aman sendiri.
- Marker wajib jinak dan bisa dibersihkan: string unik milik
  sendiri, tanpa callback ke infrastruktur orang, tanpa
  eksfiltrasi, stop-at-proof begitu dampak terbukti di akun
  sendiri.
- Catat konteks persisnya (field, encoding, role akun) agar
  repro 2–3x sesi bersih bisa diulang deterministik.
- Bila bypass butuh volume/brute-force/race di luar batas
  policy, hipotesis gugur di sini — catat dan pindah.

### 6. CVE hanya setelah stack diketahui

CVE relevan hanya bila produk + versi target terkonfirmasi dari
sumber sah (header/banner publik, docs, changelog, halaman
versi) dan asetnya in-scope.

- Cocokkan versi persis; "mirip" bukan bukti rentan.
- Cek apakah vendor sudah patch dan apakah program menerima
  known-CVE report atau menganggapnya out-of-scope/duplikat.
- Validasi manual non-destruktif di akun sendiri; output
  scanner/template mentah bukan finding.
- Bila versi tidak bisa dikonfirmasi tanpa probing agresif,
  catat `INCOMPLETE` dan berhenti; jangan menebak.

### 7. Anti-duplikat sebelum submit (gerbang terakhir)

Sebelum draft dianggap siap, jalankan verdict tertulis:

- Cari report disclosed dengan class + fitur + root cause yang
  sama. Kemiripan judul tidak cukup; bandingkan root cause dan
  prasyarat.
- Cek known-issue/changelog vendor dan catatan anti-duplikat
  internal (`~/MEMORY.md`,
  `~/memory/topics/hunt-history-closed.md`,
  `~/memory/topics/bounty-reports-awaiting.md`) — termasuk
  lane Mena Wan agar tidak double garapan.
- Nilai risiko duplikat: `RENDAH` / `SEDANG` / `TINGGI`, dengan
  alasan satu baris. `TINGGI` = jangan bakar quota/slot;
  pivot ke varian horizontal (fitur/role/konteks lain dengan
  root cause sama tapi dampak/prasyarat beda nyata) atau kill.
- Pastikan bukti differential + repro 2–3x sesi bersih sudah
  ada sesuai playbook. Intel sejarah tidak menggantikan PoC
  sendiri.

## Template output

### Pre-hunt brief (sebelum eksekusi)

```text
[PROGRAM] (Skor: X/10) — Rekomendasi: LANJUT / LANJUT SELEKTIF / SKIP
Link resmi:
SCOPE LOCK: aset in-scope / OOS eksplisit / teknik terlarang / reward / ambang IDOR
HISTORY: class terbayar teratas / class jenuh / fitur sepi / report terakhir
SURFACE PRIORITAS: 1) ... 2) ... 3) ... (label resmi/historis/dataset)
PLAN: fitur → hipotesis → bukti kena → kill criteria
RISIKO DUPLIKAT AWAL: RENDAH/SEDANG/TINGGI — alasan
NEXT: langkah pertama konkret / alasan skip
```

### Anti-duplikat verdict (sebelum submit)

```text
KANDIDAT: [class] di [fitur] — root cause satu kalimat
REPORT MIRIP TERDEKAT: judul/sumber/tanggal + beda root cause/prasyarat
KNOWN-ISSUE INTERNAL/VENDOR: ada/tidak — rujukan
RISIKO DUPLIKAT: RENDAH/SEDANG/TINGGI — alasan
REPRO: 2-3x sesi bersih, differential akun sendiri: ya/belum
VERDICT: DRAFT SIAP (tunggu gas user) / PIVOT VARIAN / KILL
```

## Ledger notes per target

Simpan di `~/workspace/hunt-sweep/<slug>/notes.md`, append-only
per sesi:

```text
[YYYY-MM-DD] INTEL | scope lock ringkas | history verdict | surface terpilih | panggilan tool (nama+query) | risiko duplikat | rekomendasi lanjut/skip
```

Jangan simpan secret, cookie, token, atau isi report privat di
notes. Ringkasan disclosed publik + rujukan sumber saja.

## Kill criteria skill ini

Berhenti dan catat, jangan memaksa:

- Scope resmi melarang teknik yang dibutuhkan hipotesis.
- Sejarah menunjukkan class/fitur target jenuh + risiko
  duplikat TINGGI tanpa varian nyata.
- Nominal realistis di bawah ambang user (IDOR/BOLA/ATO
  <$500; pengecualian audit Solidity tetap gas).
- Satu-satunya jalan bukti butuh data/akun orang lain, volume
  tinggi, atau endpoint internal/metadata.
- Kuota intel habis dan fallback publik tidak menjawab —
  status `INCOMPLETE`, bukan NO_FINDING.

## Checklist verifikasi sebelum lapor ke user

- [ ] Scope lock dari halaman resmi, bukan dari dataset/sejarah.
- [ ] Rekomendasi lanjut/skip eksplisit, skor 1–10, cash tidak
      dipermanis (finding/draft ≠ payout).
- [ ] Setiap klaim sejarah punya sumber + tanggal; nominal
      historis dilabeli historis.
- [ ] Panggilan tool hemat dan tercatat di notes; tidak ada
      secret di argumen/log/notes.
- [ ] Kandidat finding lolos verdict anti-duplikat tertulis
      sebelum disebut siap draft.
- [ ] Tidak ada submit/signup/spend dari fase intel ini.
