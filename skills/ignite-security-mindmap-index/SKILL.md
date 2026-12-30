---
name: Ignite Security Mindmap Index
description: Indeks referensi mindmap keamanan Ignitetechnologies/Mindmap (Hacking Articles) untuk memilih teknik audit in-scope; pointer saja, bukan salinan materi.
---

# Ignite Security Mindmap Index

## Apa ini
Repo `Ignitetechnologies/Mindmap` (~9.6k stars) berisi ~77 folder mindmap (PNG/PDF) per topik: AD Enumeration/Pentest, Burp Suite, Censys, Impacket, Mimikatz, NetExec, Nmap, Red Team Dorks, XSS/SSRF tools, sqlmap, ffuf/gobuster/wfuzz/httpx/feroxbuster, WPScan, Blue Team/Forensics, MITRE ATT&CK, compliance (SOC 2, ISO, GDPR, HIPAA), dan lain-lain.

## Cara pakai
- Gunakan sebagai checklist pemilihan sudut audit saat target in-scope sudah jelas: buka folder topik yang relevan saja, jangan clone seluruh repo.
- Cocokkan dulu dengan skill yang sudah ada di `~/workspace/custom-skills/` (AD, Burp, privesc Linux/Windows, credential dumping, Nmap, Android, wireless, web app, bug bounty semuanya sudah tercakup) — mindmap hanya pengingat visual, bukan sumber teknik baru.
- Repo tidak punya file lisensi: baca untuk referensi pribadi saja, jangan redistribusi/salin gambar atau teksnya ke laporan/dokumen publik.

## Scope guardrails
- Teknik dari mindmap hanya dijalankan pada program bug bounty/audit resmi yang in-scope, akun test sendiri, atau lab lokal.
- Topik red-team/credential (Mimikatz, DCSync, LSASS) default di luar scope bug bounty web; hanya relevan bila program eksplisit mencakup AD/internal dan dengan izin tertulis.
- Jangan install/execute tool tak dikenal dari tautan mindmap; verifikasi tool resmi dan aturan program (scanner/rate limit) sebelum jalan.
