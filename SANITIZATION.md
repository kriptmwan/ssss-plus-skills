# Sanitization report (30 Dec 2026)

Copy-time redaction counts (values never logged):

- aws_key: 26
- bearer: 8
- email_personal: 0
- gh_token: 1
- handle_mway31: 4
- handle_test: 0
- jwt: 3
- name: 0
- secret_assign: 16
- sk_key: 1
- slack: 0

- skills copied: 1087
- files copied: 6569
- skipped secret-like files: 0

Excluded: `node_modules/`, `.git/`, `__pycache__/`, `.env*`, `*.pem`, `*.key`, `*.pyc`.
Personal handles/emails replaced with placeholders. Example/dummy secret-shaped strings redacted too, so GitHub secret scanning should not trip on teaching examples.
