# CLI hunt toolkit (user, 14 Dec 2026)
- mitmproxy 12.3.1 ~/workspace/tools/mitmproxy/.venv/bin/mitmproxy — intercept/modify HTTP(S), Python addons.
- Nuclei v3.3.7 ~/workspace/tools/nuclei/nuclei — template scanner; recon/new assets only, raw output = duplicate/OOS risk.
- Nikto 2.6.1 PERL5LIB=~/workspace/tools/nikto/perl5 perl ~/workspace/tools/nikto/program/nikto.pl — server config, .env/.git, headers.
In-scope + throttled only, program rules bind (many ban scanners).
Workflow: 1) mitmproxy 127.0.0.1:8080 manual API analysis 2) nikto -h target config check 3) nuclei -u target template scan. Verify scope first.
