# Teknik — resep efek yang sudah teruji

Resep generik; angka titik awal terbukti enak, bukan hukum. Font/warna/
konten milik brand user. Di sini aturan pilihnya; kode di file detail.

## 1. Tipografi hidup — resep yang berhasil vs yang gagal

Kaku: KAPITAL SEMUA, font lebar 800, selalu tengah, stagger sama, tanpa
penekanan/variasi ukuran. Hidup: sentence case 500, SATU kata kunci diberi
penekanan, tanda baca (bila ada) menyusul terpisah, ukuran/arah bergantian,
sebagian kalimat dekat objeknya, gelap bergantian terang.

> **Peringatan bentuk.** Pill biru mengembang dari kiri + sparkle di sudutnya
> adalah TANDA TANGAN satu proyek, bukan aturan. Yang jadi aturan hanya:
> kalimat punya penekanan. Sorotan kata adalah SATU cara dan OPSIONAL —
> banyak opener baik tanpa sorotan (kata per kata redup → penuh, ukuran,
> jeda, ikon/UI di samping kata). Bila dipakai, BENTUK dipilih di style brief,
> konsisten dalam satu video, tidak wajib di setiap kalimat; ORNAMEN
> (bintang, titik, garis kilat) opsional dan diturunkan dari bentuk brand.
> Dua proyek berbeda dengan pill + bintang yang sama = menyalin kulit.

**Menu penekanan** (satu per video; `tanpa` sah): `tanpa` redup→penuh/ukuran/
jeda/ikon · `pill` blok mengembang · `under` garis bawah menggambar ·
`marker` stabilo miring · `box` kotak garis tipis · `color` warna kata saja ·
`strike` coret lalu pengganti. Rasa/kecocokan + CSS/JS: detail tipografi.

Urutan satu kalimat bersorotan: teks masuk (`inUp`/`inLeft`) → 0,4–0,6 dtk
kemudian `mark(hl)` menggambar bidang/garis lalu memunculkan katanya →
`popDot(txt2)` 0,25 dtk setelahnya, HANYA bila kalimatnya memang bertanda
baca. Tanpa sorotan: pintu teks saja; hapus span `.hl`, dan hapus `.txt2`
bila tanpa tanda baca (default judul/klaim). Hanya `.txt` yang di-split per
huruf; sorotan dan tanda baca punya tween sendiri.

**Aturan keras tipografi:**
1. Sentence case, bobot 500–600. KAPITAL SEMUA + bobot 800 + font lebar
   hanya untuk SATU adegan penekanan, bukan semua.
2. Sorotan kata OPSIONAL — diputuskan di style brief, bukan bawaan. Bila
   dipakai: satu bentuk per video, tidak wajib di setiap kalimat, berbeda
   dari proyek sebelumnya; ornamen tidak default. Bila tidak: penekanan dari
   urutan kata, ukuran/bobot, redup → penuh, jeda, atau objek di samping
   kata. Yang ditolak tetap kalimat datar tanpa penekanan apa pun.
3. Dua adegan berturut-turut tidak boleh sama dalam satu pun dari ukuran (sm/md/lg/xl),
   arah masuk (inUp/inLeft), dan posisi (tengah / dekat objek / kiri-atas).
4. Kalimat panjang dipecah dua baris dengan bobot berbeda (500 lalu 600),
   atau baris kedua jadi `.txt2` yang pop menyusul.
5. Judul, klaim, frase pendek DEFAULT TANPA TITIK (terutama ≤ 4 kata / satu
   baris). Tanda baca hanya bila mengubah arti atau irama: `?` pertanyaan
   sungguhan, titik untuk gaya dua kalimat pendek berturut-turut yang
   disengaja, `!` sangat jarang. Diputuskan sekali di style brief dan
   konsisten; bila dipakai, elemen terpisah yang muncul terakhir
   (`.txt2` + `popDot`) — jangan menambah titik hanya karena resepnya punya
   `popDot`.
6. Teks yang menempel pada objek (mockup, kartu) diposisikan di sisinya
   (`.pos` + left/top), bukan dipaksa ke tengah di atas objek.

## 1b. Kontras: latar tunduk pada teks

96 batang putih ber-bloom lebih terang dari judul = huruf kehilangan tepi.

- **Kantong teks**: luminance latar ≤ 25 % untuk teks putih, ≥ 80 % untuk
  ink. Latar ramai → `.pocket` (radial gelap 55 % → transparan) di bawah
  teks, menyala bersamanya.
- **Elemen latar apa pun**: warna palet sisi GELAP (bukan putih), opacity
  ≤ .35 di kantong, elemen terang ≤ 40, kecil. Bloom threshold ≥ .55,
  hanya objek.
- **Uji**: frame judul penuh ke grayscale — latar seterang huruf = terlalu
  ramai; teks disembunyikan, latar harus TENANG. Selang-seling gelap–terang
  antar adegan mengalahkan efek apa pun di dalam adegan.

## 2. Motion blur berarah — `feGaussianBlur` SVG

`filter: blur()` CSS mengabur ke segala arah → "tidak fokus". Motion blur AE
mengabur SEARAH gerak; `feGaussianBlur` menerima `stdDeviation="x y"`
terpisah (gerak horizontal: `${v} ${v*0.08}`). Lebarkan kotak filter
(x/y −70 %, width/height 240 %) agar ekor tidak terpotong. Tween 30→0 saat
masuk, 0→50 saat keluar, sumbu ikut arah gerak. Pasang filter saat tween
mulai, LEPAS saat selesai (`filter:'none'`) — elemen yang terus memakai
filter SVG dirasterisasi ulang tiap frame, mahal. Kode: detail kamera.

## 3. Kamera: push-through (opsional, termotivasi)

Salah satu transisi menu §4c — jatah ±1 per video, hanya bila ada alasan
(§4b), bukan transisi antar semua segmen. Pada rig `#world`: dorong MASUK
ke teks yang pergi (`scale` ke ~2, `power2.in` = makin cepat, 0,5 dtk), cut,
tarik MUNDUR dari teks baru yang lahir oversized (dari 1,5, `power3.out`,
0,95 dtk). Lompatan scale di cut tidak terlihat karena frame kosong /
tertutup light leak — sengaja, ini teknik filmnya. `transformOrigin`
menunjuk POSISI TEKS (tengah hero; ~'50% 22%' teks di atas) — zoom menuju
subjek. Sinkron kamera WebGL (`camZ`) menambah kedalaman, tapi rig DOM yang
membawa perasaan "kamera". Kode `camThrough`: detail kamera.

## 3b. Ukuran shot — kamera ke elemen (supaya tidak statis)

"Zoom in-out" berarti **pergantian ukuran shot**: kamera mendekat ke elemen
yang sedang bercerita, lalu mundur. Napas kamera beberapa persen (§4b)
hampir tidak terlihat — lapisan dasar, bukan jawaban bila video statis.

- **Wide** seluruh komposisi (banyak elemen / teks lebar dibaca bersama) ·
  **medium close-up** elemen utama + sedikit konteks, target mengisi
  ~sepertiga–setengah frame · **close-up** satu elemen/detail mengisi
  sebagian besar frame (penekanan, momen aksi, detail kecil terbaca).
  Skala dihitung dari ukuran elemen, bukan angka tetap.
- Fokus = pusat elemen yang *sedang* bercerita; kamera menyambut, bukan
  mengejar. Ikuti ketukan isi (dekat A → wide → dekat B), variasikan ukuran.
- Dua tempo: perpindahan ringkas in-out + push pelan sine saat menahan
  (termasuk penutup logo/CTA — jangan membeku). Cut boleh langsung close-up,
  video boleh dibuka close-up. Teks muncul setelah kamera tiba; bolak-balik
  lebih cepat dari sempat membaca = pusing.
- Rig `CAM{s,fx,fy}`+`shot()`/`cutTo()`/`frameOn()`/`applyCam()` klem tepi;
  dunia overscan. Satu sistem skala/pembungkus: `shot()` jangan ditumpuk
  tween `scale` `#world` lain; napas di dalam `applyCam`. Explainer:
  `look()`=shot, `home()`=wide. Label/caption di HUD luar rig; kamera lokal
  dan getaran impact di pembungkus terpisah. Periksa puncak shot: teks/tepi
  dunia tak terpotong; raster ≥ skala × ukuran tampil. Kode: detail kamera.

## 4. Pan 3D menyusur kalimat

Untuk 1 (maks 2) segmen istimewa: kalimat LEBIH LEBAR dari frame, kamera
menyusurinya, tiap kata bangun saat dilewati. `x` menaruh pivot di tengah
frame, `xPercent` (relatif lebar kalimat, bebas lebar font) membawa kamera
−6 → −94 dalam 2,9 dtk `power1.inOut`, `rotateY` berayun 10° → −10°
(parent `perspective`). Kata di DEPAN kamera redup (~20 %) menunggu, yang
sudah dilewati tetap terang; stagger kata = `panDur/(nKata-1) * 0.95`.
`rotateY` berayun (bukan statis) = dolly melengkung; kamera WebGL ikut
geser `camX` searah untuk paralaks latar. Kode: detail kamera.

## 4b. Transisi antar adegan — hierarki yang benar

Murahan: whip translasi (gap hitam) dan spin/yaw/roll kejut (preset editor).

1. **Kamera bernapas** (selalu): drift `sine.inOut` ±4–5 %/adegan, arah
   bergantian, tanpa lompatan/sentakan. Lapisan dasar, bukan zoom (§3b).
2. **Koreografi beririsan**: lama keluar cepat (`power2.in`, blur berarah)
   SAMBIL baru masuk — irisan waktu yang menghidupkan, bukan efek kamera.
3. **Object wipe**: ornamen brand dekat lensa menutup frame di cut
   (z ≈ camZ−3, scale ~2× tinggi frame di jarak itu, diagonal
   `power1.inOut` ~1 dtk, puncak di cut, arah bergantian). Tween lama pada
   properti yang sama membunuh wipe — cek overlap.
4. **Zoom termotivasi** ±1/video hanya beralasan (menyelam ke layar/lubang
   logo); zoom UI klik (§8) bahasa demo, tidak dihitung jatah.

Element-driven exit juga bagus: elemen lama terbang MELEWATI lensa
(scale ~2.2 + blur + stagger), kamera menyusul halus tanpa lompatan.

### 4c. Menu transisi — bukan balok persegi yang menyapu

Balok datar raksasa = aneh/murah. Minimal DUA jenis/video, SATU berkedalaman,
wipe ≤2×:

1 push-through 3D (`translateZ` beda, perspective 1400px) · 2 kartu/objek
`rotateY` −35°→0 dari kedalaman · 3 objek berketebalan melewati lensa
1→2,5× + blur · 4 sapuan cahaya menutup 40–60 % frame · 5 mask bentuk brand
· 6 whip 120–200 px + blur 18 px, 0,3 dtk · 7 rack focus · 8 koreografi
beririsan tanpa cut · 9 ganti latar di balik #1–#5. Tabel rasa/cara: detail kamera.

Ditolak sebagai default: persegi/balok warna datar menyapu penuh frame,
garis tipis menyapu, satu jenis diulang di semua cut. Wipe hanya bila
objeknya bermakna dan berkedalaman. Transisi tanpa cut yang dibawa objek
ada di `opener-konsep.md` → "Menu transisi yang dibawa benda". Medan warna
palet yang MENJADI latar babak berikutnya (logo tetap, berbalik warna di
garis medan) bukan balok dekoratif: boleh, ≤ 2× per video.

## 5. Light leak transisi

Bukan garis cahaya menyapu (murahan), tapi bola cahaya lembut merembes dari
tepi, bergantian kiri/kanan: div bulat ±2400px, radial-gradient inti terang
→ transparan, `blur(64px)`, `mix-blend-mode:screen`, di lapisan PALING ATAS
(di atas vignette; cahaya di depan lensa, bukan properti dunia). Masuk
`sine.in` 40 % durasi → keluar `sine.out` 60 %, drift diagonal pelan, warna
aksen brand.

## 6. Glow yang benar

**Glow di semua judul = teks kusam dan norak.** Judul: putih penuh +
`text-shadow: 0 4px 28px rgba(0,0,0,.5)` saja (drop shadow keterbacaan).
Glow disimpan untuk OBJEK produk yang memang ada di konsep: tile/kartu (rim
border terang + inner glow dari bawah), mockup, ornamen, bar spektrum.
Elemen realistis (baris app store, tombol) TANPA glow — makin realistis,
makin salah glow-nya. Bloom WebGL `threshold ≥ 0.5`; threshold rendah
membuat latar ikut mekar dan seluruh frame putih.

## 7. Latar Three.js

Lapisan belakang→depan, semua diikat `state` (resep: detail latar): nebula
fbm `NormalBlending` (JANGAN additive — menumpuk lewat bloom → putih) dengan
horizon menyala dan atas diredupkan; debu 1000–1500 `Points`; grid lantai
fade JAUH sebelum horizon, opasitas 0.2–0.6; ornamen 3D ekstrusi bevel
`MeshStandardMaterial` (Basic = flat = PPT), goyang sumbu Y sinus ±0.55 rad
JANGAN putar penuh (pipih dari samping = garis); tunnel partikel pendek
≤300 opasitas ≤0.6; bloom `UnrealBloomPass(.75–.95, .7, .52)` + denyut
beat; kamera WebGL dolly per adegan + sway + shake beat. Gradient murah:
div `screen` radial aksen bawah-tengah DI DALAM rig `#world`.

## 7b. Latar terang & pergantian latar antar adegan

Contoh (bukan templat): gelap masalah → terang solusi → gelap penekanan →
blok CTA. Terang bisa gradien/pastel blob/solid/kertas/foto. Resep `.paper`:
detail latar.

Kapan: direncanakan di brief (mood/topik berubah, ritme warna brand, aksi
layar). Satu mood boleh satu warna asal tetap BERGERAK (§7c). Tidak sah:
gelap otomatis karena starter, pergantian tanpa pemicu/cross-fade tanpa
sebab. Ganti di cut/ketukan/di balik wipe/akibat aksi; teks `.ink`, `.pocket`
mati di terang, vignette 0,3–0,4, bloom mati.

## 7c. Menu gerak latar — "gerak tiap detik" bukan berarti benda melintas

Dipilih di brief dari menu ini, berbeda dari proyek sebelumnya (jangan
default batang cahaya melesat):

1 bertekstur + napas + gerak halus · 2 gradien berpindah/berputar 8–15 dtk ·
3 blob 2–4 drift ±60 px 4–6 dtk · 4 grain/kertas hidup offset dari `t` ·
5 sapuan cahaya sekali/segmen · 6 bentuk geometris besar berputar 20–40 dtk,
2 parallax · 7 partikel NAIK pelan (opacity ≤ .35 di kantong) · 8 grid
bernapas 1.0↔1.04, 6–10 dtk, tanpa scroll · 9 teks hantu raksasa kontras
rendah · 10 foto Ken Burns + parallax 2 lapis, gradasi sisi teks · 11 aliran
horizontal HANYA tema kecepatan/aliran (sudah 2 proyek berturut → hindari
kecuali cara jelas baru) · 12 medan warna palet bergantian snap 0,15–0,3 dtk.
Rasa/catatan tiap bahasa: detail latar.

Satu bahasa per opener (boleh dua bila latar berganti antar segmen), ditulis
di style brief baris "gerak latar", terpisah dari "tanda tangan gerak"
(objek/teks). Berlaku juga untuk WebGL §7: nebula drift + napas = #1, debu
naik = #7, tunnel/rush = #11. Latar tidak pernah diam; pergantian warna
(§7b) boleh ditambahkan di atas bahasa mana pun.

## 7d. Menu permukaan latar — gradien, cahaya, tekstur (jangan flat)

Aturan kantong teks (§1b) bukan perintah latar flat satu warna. Menu (semua
dari token palet; CSS: detail latar): a. glow horizon (gelap) · b. duotone
diagonal · c. mesh terang blob 800–1200 px drift ±60 · d. spotlight + tint ·
e. langit berlapis · f. tekstur + tint (kertas/grain `feTurbulence`,
multiply/overlay, opacity .1–.3) · g. grainy gradient. Flat satu warna
hanya arah "poster color-block" (beri grain/tekstur) dan "flat pop berfoto"
(medan flat berganti cepat, selalu diisi bentuk/objek bergerak). Setiap
latar ≥ 2 lapis (dasar + cahaya/tekstur/blob); warna dari palet tema, bukan
hitam/putih murni.

**Grainy gradient**: gradien jenuh lembut DI BENTUK (tepi tajam, isi lembut;
palet 2–3 warna berjauhan) + butiran monokrom halus seluruh frame — cetak/
analog dan dither anti-banding. Resep/opacity/encode (`-crf 10–12 -tune
grain`, periksa MP4; unggah ulang rendah menghilangkan butiran): detail
latar. Kulit, bukan kerangka — konsep dari `opener-konsep.md`.

## 7e. Menu gaya render objek — satu keluarga per video

Pilih satu keluarga per video, atau dua bila pergantiannya dijadikan momen
(flat berputar ternyata benda 3D); mencampur tanpa alasan = kumpulan aset
stok. Keluarga (ciri/cara web/kecocokan: detail latar): flat solid · flat +
titik warna · soft 3D/clay · glossy 3D · kaca/bola bercahaya · isometrik ·
logam/marmer realistis · garis neon di gelap · ilustrasi karakter flat.
Objek realistis paling efisien dari generator/render 3D lalu dianimasikan
sebagai lapisan (parallax, masuk/keluar, DOF palsu) — jangan memaksa
Three.js bila hasilnya jauh di bawah. Gaya render ditulis di style brief,
berbeda dari proyek sebelumnya.

## 8. Tile ikon & mockup UI

**Tile ikon** (SATU opsi menyajikan fitur, bukan default — menu lengkap
`opener-konsep.md`; jumlah mengikuti fitur, tidak selalu tiga): rounded-square
±210px, rim border aksen terang 2px, inner glow dari bawah (radial 50%
115%), ikon stroke putih 3.5–4.5 + `drop-shadow`, label 1–2 kata. Masuk
`back.out(1.9)` stagger 0.15.

**Mockup UI**: bezel `border-radius` besar + layar `overflow:hidden`; isi
memakai FONT & WARNA PRODUK ASLI (dinilai sebagai "aplikasinya", bukan
dekorasi). Elemen hidup di dalamnya (spektrum, angka, sparkline) dari sumber
data yang sama dengan latar 3D. Masuk sebagai OBJEK (naik dari bawah frame,
rotateY ±10–24° parent `perspective`), bukan kolom layout. Animasi UI
app/SaaS lengkap: `opener-konsep.md` "Animasi UI untuk app & SaaS".

**Kamera mengikuti UI** (UI penuh + kursor saja = rekaman diam, klik tak
terbaca): dekati 0,3–0,5 dtk sebelum kursor tiba (scale 1,4–2,2,
`power2.inOut` 0,6–0,9 dtk, target di atas tengah) → klik terbaca (kursor
berhenti ±0,2 dtk, tombol .92→1, kamera diam) → ikuti hasil (mundur/geser
0,7–1 dtk). Hanya 1–3 klik penting/babak; adegan tenang boleh tanpa zoom;
masuk-keluar < ±1,5 dtk = pusing; tanpa blur radial. Kode `camTo`/`camWide`
(kursor DI DALAM `ui`): detail objek & footage.

## 9. Ketikan & angka hidup (deterministik)

Ketikan hanya untuk teks yang memang diketik di dunia konsep (pesan,
perintah, pencarian inti produk) — bukan kotak input di setiap opener.
Ketikan: tween `i:0→n`, `ease:'none'`, `textContent = str.slice(0,
Math.round(o.i))` — BUKAN setInterval. Counter: `f(t) = base + (t −
tStart)`, format di render loop. Sparkline/spektrum: jumlah sinus beda
frekuensi atas `t` — murah, organik, reproducible.

## 9b. Video sebagai layer footage

Klip video bisa jadi layer seperti footage AE — dipotong, diposisikan,
di-mask, di-grade, dianimasikan bersama elemen lain; semua starter membawa
helper `clip()`. Kuat bila gerak nyata adalah bukti (rekaman layar produk,
orang memakai produk, proses, suasana): satu momen penekanan 3–8 dtk, bukan
pengganti seluruh motion design — teks/angka/anotasi/transisi tetap hidup
di atas/sekitarnya. Gambar diam cukup → pakai gambar.

Sumber ditanyakan ke user: file user prioritas; Higgsfield bila disetujui
(cek biaya, jauh lebih mahal dari gambar; gambar gaya proyek →
image-to-video); stok berlisensi. Konteks faktual: label
"ilustrasi/rekonstruksi"; wajah orang nyata tidak di-generate. MP4 H.264
`yuv420p`/`+faststart` atau WebM VP9, tanpa suara, 720p–1080p, dipotong;
deliverable `index.html`+`assets/`, sebutkan ke user. Animasikan PEMBUNGKUS
(perangkat/wadah/belahan/layar penuh bergrade), atur `in/out`/`rate`/`hold`;
isi ikut jam timeline — jangan `autoplay`/`loop`/`play()` sendiri;
sembunyikan di luar rentang; ≤2–3 klip bersamaan; periksa `snap.mjs` di
detik berklip. API/ffmpeg: detail objek & footage.

## 10. Jebakan

| Gejala | Sebab | Obat |
|---|---|---|
| Seluruh frame putih menyala | bloom threshold rendah + additive layers | threshold ≥.5; latar NormalBlending |
| Elemen muncul mendahului animasinya | selector CSS lebih spesifik dari state-awal `opacity:0` | jangan tulis opacity di selector spesifik; GSAP yang beri nilai akhir |
| Edit JS "tidak ngefek" | browser cache module (heuristic) | server `Cache-Control: no-store` |
| Ornamen 3D jadi garis putih | benda pipih diputar penuh sumbu Y | goyangan sinus, bukan rotasi penuh |
| Ekor blur terpotong kotak | filter region default 110% | x/y -70%, width/height 240% |
| Teks "gelap/kusam" | tumpukan glow menghisap kontras | hapus glow judul, putih penuh |
| Pita terang memotong teks di horizon | garis grid menumpuk di titik temu | fade grid sebelum horizon |
| Scrub menghasilkan gambar beda-beda | ada random/akumulasi di render | lihat daftar larangan determinisme |
| Teks patah/selebar salah saat split | split sebelum font termuat | tunggu `document.fonts.ready` |
| Huruf/pill "flash" sebelum masuk | `set(autoAlpha:1)` lalu `fromTo(immediateRender:false)` mulai beberapa frame kemudian | state awal `.ch`/`.hl-t`/tanda baca `opacity:0` DI CSS |
| Kartu kontrol/teks bergetar lebarnya saat angka berjalan | digit proporsional (1 lebih sempit dari 8) | `font-variant-numeric:tabular-nums` + `min-width` pada elemen angka |
| Screenshot scrub tertinggal/sinkron | GSAP lazy di tick berikutnya, rAF dithrottle tab tersembunyi | `OPENER.seek(t)` = pause + `tl.time(t)` + `gsap.ticker.tick()` + `render(t)` |

## Detail Files

Buka dengan `muse.read`:

- `~/workspace/custom-skills/bang-motion/references/techniques-typography.md` — §1: menu penekanan, CSS `.line`/
  `.hl`, markup, JS pintu teks/`mark`/`popDot`. Buka saat menulis teks.
- `~/workspace/custom-skills/bang-motion/references/techniques-camera.md` — §2–§5: blur, `camThrough`, rig shot,
  pan 3D, tabel transisi. Buka saat menulis kamera/transisi.
- `~/workspace/custom-skills/bang-motion/references/techniques-backgrounds.md` — §7–§7e: Three.js, `.paper`,
  menu gerak/permukaan, grainy gradient, gaya render. Buka saat latar/objek.
- `~/workspace/custom-skills/bang-motion/references/techniques-objects-footage.md` — §8–§9b: tile/mockup,
  `camTo`/`camWide`, `clip()`/ffmpeg/footage. Buka saat mockup/klip.
