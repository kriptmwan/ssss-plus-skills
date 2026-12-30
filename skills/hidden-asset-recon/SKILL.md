# Hidden-asset recon + business logic (user tip, 14 Dec 2026)
In-scope only, throttled, draft only, PoC 1-2 samples max.
Recon minim saingan: favicon hash/copyright via Shodan/Censys (staging/admin tak terdaftar), VHost fuzzing Host header, subdomain redirect tetap fuzz path-nya, SSL kedaluwarsa = server terlupakan.
Eksploitasi: IDOR/priv-esc lintas peran CRUD, HTTP method fuzzing (POST/PUT/PATCH/DELETE di endpoint terkunci), token lifecycle (logout/password change/cross-account), baca JS bundle/.map manual.
Strategi: scanner mentah = duplicate; otomasi hanya monitor aset baru. Chain bug kecil -> ATO. PoC dampak bisnis nyata.
