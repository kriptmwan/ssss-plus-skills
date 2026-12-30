<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# IaC Security — Ansible Detail and Full Prevention Checklist

Measured Ansible secret-exposure detail and the full prevention checklist. Open when auditing Ansible playbooks or running a full IaC review.

## Ansible Security

### Secrets in `environment:` Reach the Remote Command Line

`environment:` on a task looks like the safe alternative to a password in a
command's arguments, and it is not. The action plugin prepends the variables to
the module command (`ansible/plugins/action/__init__.py`, before the
connection plugin sends it), so the target host runs
`/bin/sh -c 'VAR=value python3 .../AnsiballZ_command.py'`. For as long as the
task runs, the value is in that process's `/proc/<pid>/cmdline`, readable by
every local user unless `/proc` is mounted with `hidepid`. `no_log: true`
hides the value from Ansible's output, not from the process table. Measured with
ansible-core 2.22.0 and `connection: local`: a sentinel passed through
`environment:` appeared verbatim in `ps`, the same sentinel passed through
`stdin:` did not, because module arguments travel inside the module payload.

```yaml
# VULNERABLE: the key is on the remote command line while the task runs
- name: Import the encryption key
  ansible.builtin.shell: app-cli key:import --from-env APP_KEY
  environment:
    APP_KEY: "{{ app_key }}"
  no_log: true
```

```yaml
# SECURE: the key reaches the command on its standard input
- name: Import the encryption key
  ansible.builtin.shell:
    cmd: app-cli key:import --from-stdin
    stdin: "{{ app_key }}"
    stdin_add_newline: false   # when the bytes must be exact
  no_log: true
```

The same applies one level down. A secret in the `argv:` or `command:` of
`community.docker.docker_container_exec` (for example `mysql -p<password>`)
stays readable through the Docker Engine API, which returns an exec's arguments
in `ProcessConfig` (`GET /exec/<id>/json`, measured on Engine 29.9); the
standard input is not stored there, so pass the secret with the module's
`stdin:` option to a command that reads it from standard input, and set
`no_log: true` on that task too: the module does not mark `stdin` as sensitive.
`stdin:` needs `detach: false` and does not work over a TLS-secured TCP
connection to the daemon (community.docker documents this); there, run the
command on the Docker host or pass the secret as a file mounted into the
container instead.

### Detection Patterns

```
# Leads only: list the files, then read every environment: block in full
rg -l '^\s*environment:' --glob '*.yml' --glob '*.yaml' .

# Container exec tasks: read argv:/command: of each one for a secret
rg -n -A12 'docker_container_exec' --glob '*.yml' --glob '*.yaml' .
```

---

## Prevention Checklist

### Dockerfile

- [ ] All images use a non-root `USER` directive before `CMD`/`ENTRYPOINT`
- [ ] `.dockerignore` excludes `.env`, `*.pem`, `*.key`, credentials, and secrets
- [ ] No `ARG` instructions contain secrets (use BuildKit `--mount=type=secret` instead)
- [ ] No `RUN` commands embed tokens, passwords, or API keys
- [ ] Base images are pinned to a specific version tag or SHA256 digest
- [ ] `COPY` is used instead of `ADD` unless archive extraction is explicitly needed
- [ ] Multi-stage builds are used to exclude build tools and source from the final image
- [ ] Images are scanned with Trivy, Grype, or Snyk before deployment
- [ ] `HEALTHCHECK` directive is present for orchestration readiness

### Docker Compose

- [ ] No service uses `privileged: true`
- [ ] `cap_drop: [ALL]` is set with only necessary capabilities added back
- [ ] No volumes mount `/var/run/docker.sock`, `/`, `/etc`, `/proc`, `/sys`, or `/dev`
- [ ] Volumes are mounted read-only (`:ro`) where possible
- [ ] Internal services use `expose:` instead of `ports:`
- [ ] Published ports bind to `127.0.0.1` when behind a reverse proxy
- [ ] Resource limits (`mem_limit`, `cpus` or `deploy.resources.limits`) are set for all services
- [ ] Secrets use Docker secrets or external secret management, not plaintext `environment:` values
- [ ] Networks are segmented with `internal: true` for backend services
- [ ] `security_opt: [no-new-privileges:true]` is set on all services
- [ ] `read_only: true` is set with explicit `tmpfs` mounts for writable directories

### Kubernetes

- [ ] No pod runs as `runAsUser: 0` — `runAsNonRoot: true` is set at the pod level
- [ ] `readOnlyRootFilesystem: true` is set on all containers
- [ ] `allowPrivilegeEscalation: false` is set on all containers
- [ ] `capabilities.drop: [ALL]` is set; only required capabilities are added back
- [ ] `seccompProfile.type: RuntimeDefault` (or `Localhost`) is set
- [ ] `hostNetwork`, `hostPID`, and `hostIPC` are not set to `true`
- [ ] `privileged: true` is not used
- [ ] Resource `requests` and `limits` are set for both CPU and memory on all containers
- [ ] RBAC uses namespace-scoped `Role`/`RoleBinding` instead of `ClusterRole`/`ClusterRoleBinding` where possible
- [ ] No RBAC rules use wildcard (`*`) for verbs, resources, or apiGroups
- [ ] `cluster-admin` is not bound to application service accounts
- [ ] `NetworkPolicy` exists with default-deny ingress and egress per namespace
- [ ] Secrets use `external-secrets`, `sealed-secrets`, or a CSI secret store driver, not plaintext `Secret` resources
- [ ] Pod Security Admission (or Pod Security Standards) is enforced at the namespace level
- [ ] Service accounts have `automountServiceAccountToken: false` unless API access is needed

### Terraform

- [ ] No hardcoded credentials (`access_key`, `secret_key`, `password`, `token`) in `.tf` files
- [ ] Sensitive variables use `sensitive = true` flag
- [ ] Credentials are provided via environment variables, IAM roles, or external secret managers
- [ ] S3 buckets have `aws_s3_bucket_public_access_block` with all four blocks enabled
- [ ] S3 buckets have server-side encryption enabled (SSE-KMS preferred)
- [ ] S3 buckets have versioning enabled
- [ ] Security groups do not use `0.0.0.0/0` or `::/0` for ingress (especially on ports 22, 3389, 3306, 5432)
- [ ] RDS instances have `storage_encrypted = true` with a KMS key
- [ ] EBS volumes have `encrypted = true`
- [ ] CloudTrail is enabled with `is_multi_region_trail = true` and `enable_log_file_validation = true`
- [ ] VPC Flow Logs are enabled for all VPCs
- [ ] Terraform state is stored in an encrypted remote backend (S3 + DynamoDB with SSE-KMS)
- [ ] Terraform state bucket has versioning, logging, and access controls
- [ ] `user_data` scripts do not contain inline secrets (use IAM roles or Secrets Manager)
- [ ] `deletion_protection` is enabled on production databases and critical resources

### Ansible

- [ ] Secrets reach `shell`/`command` tasks through `stdin:`, never through `environment:` or the command line; `no_log: true` is set as well
- [ ] `docker_container_exec` tasks pass secrets with `stdin:`, not in `argv:`/`command:`, and set `no_log: true`

### General IaC Practices

- [ ] All IaC files are scanned in CI/CD with tools like Checkov, tfsec, Trivy, or KICS
- [ ] Policy-as-code (OPA/Rego, Sentinel) enforces security guardrails before deployment
- [ ] IaC changes go through pull request review with security-focused reviewers
- [ ] Drift detection runs regularly to catch manual changes that bypass IaC
- [ ] Secrets scanning (Gitleaks, TruffleHog) runs on every commit to prevent credential leaks
- [ ] Infrastructure changes are applied through CI/CD pipelines, not from developer machines
