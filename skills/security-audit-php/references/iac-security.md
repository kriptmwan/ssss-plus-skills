<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Infrastructure-as-Code Security

Infrastructure-as-Code (IaC) defines cloud and container infrastructure in version-controlled configuration files, so misconfigurations deploy automatically and at scale. This reference covers Dockerfiles, Docker Compose, Kubernetes, Terraform, and Ansible secrets. Full vulnerable/secure code examples live in the detail files at the end; this file keeps the rule, the reason, the secure pattern, and how to detect it. Several findings are absences (no `USER`, no NetworkPolicy, no public-access block) — a line regex cannot prove those; check the whole file or inventory the resources.

## Dockerfile

**Running as root.** Containers default to `root` (UID 0); explicit `USER root` is the same. Root inside the container makes further exploitation and container escape significantly easier. Create a non-root user with a specific UID/GID (e.g. 1001, `--shell /bin/false`), `COPY --chown=appuser:appgroup`, and switch with `USER appuser` before `CMD`/`ENTRYPOINT`.

**Secrets in image layers.** `COPY`, `ADD`, and `RUN` create layers that persist in the image, and `ARG` values persist in image history; a secret deleted in a later layer is still extractable. Flag `.env` copied in, secret `ARG`s (values visible in `docker history`, and worse if copied to `ENV`), and tokens in `RUN` commands (e.g. `curl -H "Authorization: Bearer …"`). Secure: BuildKit secret mounts — `RUN --mount=type=secret,id=db_password …` with `docker buildx build --secret id=db_password,src=./db_password.txt .` — so the secret exists only during that `RUN` step; plus a `.dockerignore` excluding `.env`, `.env.*`, `*.pem`, `*.key`, `credentials.json`, `secrets/`.

**Unversioned base images.** A bare `FROM ubuntu` pulls mutable `latest`: a compromised registry can push a malicious tag, and a legitimate update can break or add vulnerabilities. Pin a version tag (`python:3.12-slim`); best is an immutable digest (`python:3.12-slim@sha256:…`).

**`ADD` vs `COPY`.** `ADD` fetches remote URLs with no checksum verification (man-in-the-middle) and auto-extracts tar/gzip/bzip2/xz archives (path traversal such as `../../etc/passwd`, zip bombs). Prefer `COPY` for local files; if a download is needed, `RUN wget … && echo "<sha256>  file" | sha256sum -c - && tar -xzf … && rm …`.

**Multi-stage builds.** A single stage ships compilers, package managers, source, dev dependencies, and build-time secrets. Build in a builder stage, then copy only production dependencies and compiled output into a minimal final image, running as non-root.

Detection:

```bash
# Missing USER is a whole-file property — check per file (no match = missing)
for f in $(find . -name 'Dockerfile*' -type f); do
  grep -qE '^\s*USER\b' "$f" || echo "MISSING USER: $f"
done
grep -rnE '^\s*USER[[:space:]]+root\b' --include='Dockerfile*' .
# USER after the last CMD/ENTRYPOINT is too late to apply
awk '/^[[:space:]]*(CMD|ENTRYPOINT)\b/ { last_exec = NR }
     /^[[:space:]]*USER\b/              { last_user = NR }
     END { if (last_exec && last_user && last_user > last_exec) print FILENAME": USER after CMD/ENTRYPOINT" }' Dockerfile*
# PCRE whole-file equivalent for missing USER: (?ms)\A(?!.*^\s*USER\b).*^\s*FROM\b.*\z
```

```
COPY\s+.*\.env   |   ADD\s+.*\.env
ARG\s+(PASSWORD|SECRET|TOKEN|API_KEY|PRIVATE_KEY|CREDENTIALS)
RUN\s.*curl\s.*(-H\s+["']Authorization:|--header\s.*Bearer)
RUN\s.*(PASSWORD|SECRET|TOKEN|API_KEY)=
^FROM\s+[a-z][a-z0-9._-]+(/[a-z][a-z0-9._-]+)?\s*$    # no tag or digest
^FROM\s+\S+:latest
^ADD\s            # flag for review, prefer COPY
^ADD\s+https?://  # remote fetch
```

Also: scan images with Trivy, Grype, or Snyk before deployment, and include a `HEALTHCHECK` for orchestration readiness.

## Docker Compose

**Privileged containers.** `privileged: true` disables almost all isolation — full host device access, kernel-module loading, trivial escape. Instead `cap_drop: [ALL]`, add back only what is needed (`NET_BIND_SERVICE` only for ports < 1024), `security_opt: [no-new-privileges:true]`, `read_only: true`. Dangerous capabilities: `SYS_ADMIN`, `SYS_PTRACE`, `ALL`.

**Sensitive host mounts.** `/var/run/docker.sock` gives control of the Docker daemon; `/`, `/etc`, `/proc`, `/sys`, `/dev` mounts give host compromise. Mount only specific directories, read-only (`:ro`) where possible: named volumes for data, a single config file `:ro`, `read_only: true` with `tmpfs` for `/tmp` and `/var/run`.

**Port exposure.** `ports:` publishes on the host interface; `expose:` is reachable only inside the Docker network. Never publish database/cache ports (5432, 3306, 27017, 6379 — Redis has no auth by default). Bind published ports to `127.0.0.1` when behind a reverse proxy, and segment networks: frontend/backend, with backend `internal: true` (no external access).

**Resource limits.** Without CPU/memory limits a compromised or misbehaving container can starve the host and everything on it. Set `deploy.resources.limits` (and reservations); `mem_limit`/`cpus` for compose v2 compatibility.

**Plaintext secrets.** Secrets in `environment:` or a committed `.env` are visible to anyone with repository access. Use Docker secrets (`secrets:` with `external: true`, managed via `docker secret create` in Swarm mode) or external secret management; keep only non-secret values in `environment:`.

Detection:

```
privileged:\s*true
cap_add:.*(SYS_ADMIN|SYS_PTRACE|ALL)
/var/run/docker\.sock
volumes:.*[:-]\s*/:/            volumes:.*[:-]\s*/(etc|proc|sys|dev)[:/]
ports:.*(5432|3306|27017|6379)
ports:\s*-\s*"?\d+:\d+"?        # bound to all interfaces; safe: "127.0.0.1:8080:8080"
environment:.*(PASSWORD|SECRET|API_KEY|TOKEN|PRIVATE_KEY)=
environment:\s*-\s*(PASSWORD|SECRET|API_KEY|TOKEN)\s*=\s*\S+
```

## Kubernetes

**Overly permissive RBAC.** Binding a service account to `cluster-admin`, or wildcard `apiGroups`/`resources`/`verbs: ["*"]`, lets any compromised workload take over the cluster. Use namespace-scoped `Role`/`RoleBinding` with specific verbs and resources, and `resourceNames` to restrict to named objects where possible.

**Missing NetworkPolicy.** By default all pods can reach all pods on all ports across all namespaces; the absence is the vulnerability. Add default-deny ingress and egress policies per namespace (`podSelector: {}`, no rules), then allow only specific traffic (e.g. frontend pods to backend on TCP 8080).

**Pod security.** No `securityContext` leaves the image default in force (root unless the image sets a non-root `USER`); `runAsUser: 0`, `privileged: true`, and `allowPrivilegeEscalation: true` are explicit versions. Harden: pod-level `runAsNonRoot: true`, `runAsUser`/`runAsGroup`/`fsGroup` 1001, `seccompProfile.type: RuntimeDefault` (or `Localhost`); container-level `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, with `emptyDir` volumes for writable paths like `/tmp`. Enforce Pod Security Admission/Standards at the namespace level, and set `automountServiceAccountToken: false` unless API access is needed.

**Host namespace sharing.** `hostNetwork` (bind host ports, see host traffic, reach localhost services), `hostPID` (see all host processes, ptrace, signals, `/proc`), and `hostIPC` (host shared memory) break isolation. All default to `false`; flag any `true`.

**Resource requests and limits.** Without them one pod can consume the node (noisy neighbor, denial of service). Set both CPU and memory requests (guaranteed minimum) and limits (hard ceiling; memory over limit means OOMKilled) on every container.

**Secrets in plaintext.** Kubernetes Secrets are base64-encoded, not encrypted — readable by anyone with etcd or API-server access — and hardcoded `env: value:` entries are worse. Use external-secrets-operator syncing from a vault (e.g. AWS Secrets Manager via `ClusterSecretStore`), sealed-secrets (encrypted, safe in Git), or a CSI secret store driver.

Detection:

```
kind:\s*ClusterRoleBinding[\s\S]*?name:\s*cluster-admin
(verbs|resources|apiGroups):\s*\[?"?\*"?\]?
runAsUser:\s*0        privileged:\s*true        allowPrivilegeEscalation:\s*true
# missing runAsNonRoot is an absence check on the pod spec
hostNetwork:\s*true   hostPID:\s*true           hostIPC:\s*true
env:[\s\S]*?name:\s*(PASSWORD|SECRET|API_KEY|TOKEN)[\s\S]*?value:\s*"[^"]+
kind:\s*Secret[\s\S]*?data:[\s\S]*?:\s*[A-Za-z0-9+/]+=*   # all Secrets look like this; flag for review
kind:\s*Secret[\s\S]*?type:\s*Opaque                      # not external/sealed
```

## Terraform (AWS)

**Public S3 buckets.** `acl = "public-read"` or `"public-read-write"`, and bucket policies with `Principal = "*"` (any principal, including anonymous), expose data to the internet — a common cause of large breaches. Every bucket needs `aws_s3_bucket_public_access_block` with all four settings `true` (`block_public_acls`, `block_public_policy`, `ignore_public_acls`, `restrict_public_buckets`), server-side encryption (SSE-KMS with `bucket_key_enabled = true` preferred), and versioning enabled. A missing access block or encryption configuration is an absence check per bucket.

**Security groups with open ingress.** `0.0.0.0/0` or `::/0` ingress, and all-ports rules (`from_port = 0`, `to_port = 0`, `protocol = "-1"`), expose services to the whole internet — especially SSH 22, RDP 3389, and database ports. Restrict to known CIDRs and specific ports; prefer separate `aws_security_group_rule` resources, `source_security_group_id` (e.g. only from the load balancer), and bastion-subnet CIDRs for SSH.

**Unencrypted storage and databases.** Set `storage_encrypted = true` with a KMS key on RDS and `encrypted = true` with a KMS key on EBS; both default to unencrypted. Harden RDS further: `manage_master_user_password = true` (AWS-managed password in Secrets Manager), `deletion_protection = true`, `skip_final_snapshot = false`, `multi_az = true`, `backup_retention_period = 30`, `iam_database_authentication_enabled = true`. Enable `deletion_protection` on production databases and critical resources generally.

**Missing logging and monitoring.** No `aws_cloudtrail` means no API audit logging; a VPC without flow logs means no network visibility — breach detection and forensics become impossible. CloudTrail: `is_multi_region_trail = true`, `enable_log_file_validation = true` (tamper detection), KMS key, CloudWatch Logs, management events and S3 data events (`include_global_service_events = true`). VPC Flow Logs: `traffic_type = "ALL"`, log group with `retention_in_days = 365` and KMS. Matching each `aws_vpc` to its `aws_flow_log` needs an inventory or policy tool (Checkov CKV_AWS_11, tfsec, Terrascan AC_AWS_0059) — a resource-name regex cannot decide it, because flow logs live in a separate resource.

**Hardcoded credentials.** Credentials in `.tf` files land in state files, version control, and CI/CD logs; state often holds plaintext values of all resources. Flag provider `access_key`/`secret_key`, hardcoded `password`, and tokens in `user_data`. Secure: credentials from environment variables, instance profile, or SSO; `assume_role` for cross-account access; variables with `sensitive = true` (value via `TF_VAR_…` env var or a `.tfvars` file not in VCS); Secrets Manager data sources rendered through `templatefile`. Store state in an encrypted remote backend (S3 + DynamoDB with SSE-KMS) whose bucket has versioning, logging, and access controls.

Detection:

```
acl\s*=\s*"public-read(-write)?"
Principal\s*=\s*"\*"        "Principal":\s*"\*"
cidr_blocks\s*=\s*\[?"0\.0\.0\.0/0"        ipv6_cidr_blocks\s*=\s*\[?"::/0"
from_port\s*=\s*0[\s\S]*?to_port\s*=\s*0[\s\S]*?protocol\s*=\s*"-1"
(from_port\s*=\s*(22|3389|3306|5432|27017|6379))[\s\S]*?cidr_blocks\s*=\s*\[?"0\.0\.0\.0/0"
resource\s+"aws_db_instance"(?![\s\S]*?storage_encrypted\s*=\s*true)
resource\s+"aws_ebs_volume"(?![\s\S]*?encrypted\s*=\s*true)
access_key\s*=\s*"AKIA[A-Z0-9]{16}"        secret_key\s*=\s*"[A-Za-z0-9/+=]{40}"
(password|secret|api_key|token)\s*=\s*"[^"]{4,}"
ghp_[A-Za-z0-9]{36}        github_pat_[A-Za-z0-9]{22}_[A-Za-z0-9]{59}
user_data\s*=.*<<[\s\S]*?(PASSWORD|SECRET|TOKEN|API_KEY)
```

```bash
grep -rnE 'enable_log_file_validation[[:space:]]*=[[:space:]]*false' --include='*.tf' .
grep -rnE 'is_multi_region_trail[[:space:]]*=[[:space:]]*false' --include='*.tf' .
```

## Ansible

**Secrets in `environment:` reach the remote command line.** It looks like the safe alternative to a password in arguments, and it is not: the action plugin prepends the variables to the module command (`ansible/plugins/action/__init__.py`, before the connection plugin sends it), so the target runs `/bin/sh -c 'VAR=value python3 …/AnsiballZ_command.py'`. While the task runs, the value sits in `/proc/<pid>/cmdline`, readable by every local user unless `/proc` is mounted with `hidepid`. `no_log: true` hides it from Ansible's output, not from the process table. Measured with ansible-core 2.22.0 and `connection: local`: a sentinel passed through `environment:` appeared verbatim in `ps`; the same sentinel passed through `stdin:` did not, because module arguments travel inside the module payload.

Pass secrets on standard input instead, with `stdin_add_newline: false` when the bytes must be exact, and keep `no_log: true`:

```yaml
- name: Import the encryption key
  ansible.builtin.shell:
    cmd: app-cli key:import --from-stdin
    stdin: "{{ app_key }}"
    stdin_add_newline: false
  no_log: true
```

The same applies one level down: a secret in the `argv:`/`command:` of `community.docker.docker_container_exec` (e.g. `mysql -p<password>`) stays readable through the Docker Engine API, which returns an exec's arguments in `ProcessConfig` (`GET /exec/<id>/json`, measured on Engine 29.9); stdin is not stored there. Use the module's `stdin:` option and set `no_log: true` — the module does not mark `stdin` sensitive. `stdin:` needs `detach: false` and does not work over a TLS-secured TCP connection to the daemon (community.docker documents this); there, run the command on the Docker host or pass the secret as a file mounted into the container.

Detection is leads only — read the blocks in full:

```bash
rg -l '^\s*environment:' --glob '*.yml' --glob '*.yaml' .        # read every environment: block
rg -n -A12 'docker_container_exec' --glob '*.yml' --glob '*.yaml' .  # read argv:/command: for a secret
```

## General IaC Practices

- Scan all IaC in CI/CD (Checkov, tfsec, Trivy, KICS) and enforce guardrails with policy-as-code (OPA/Rego, Sentinel) before deployment.
- Route IaC changes through pull-request review with security-focused reviewers; apply through CI/CD pipelines, not developer machines.
- Run drift detection regularly to catch manual changes that bypass IaC.
- Run secrets scanning (Gitleaks, TruffleHog) on every commit.

## Detail Files

- `~/workspace/custom-skills/security-audit-php/references/iac-security-docker.md` — full vulnerable/secure Dockerfile and Docker Compose examples with detection patterns. Open when auditing a Dockerfile or Compose file and the summaries above are not enough.
- `~/workspace/custom-skills/security-audit-php/references/iac-security-kubernetes.md` — full vulnerable/secure Kubernetes manifests (RBAC, NetworkPolicy, pod security, host namespaces, resources, secrets). Open when auditing Kubernetes manifests.
- `~/workspace/custom-skills/security-audit-php/references/iac-security-terraform.md` — full vulnerable/secure Terraform HCL (S3, security groups, encryption, logging, credentials). Open when auditing Terraform/AWS configuration.
- `~/workspace/custom-skills/security-audit-php/references/iac-security-ansible-checklist.md` — the Ansible secret-exposure detail in full plus the complete per-domain prevention checklist. Open when auditing Ansible playbooks or running a full IaC review against the checklist.
