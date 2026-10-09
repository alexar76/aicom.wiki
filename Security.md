# Security

> Full doc: [`docs/security.md`](https://github.com/alexar76/aicom/blob/main/docs/security.md) · RBAC: [`docs/admin-panel-rbac.md`](https://github.com/alexar76/aicom/blob/main/docs/admin-panel-rbac.md)

## Public demo disclaimer

**[magic-ai-factory.com](https://magic-ai-factory.com)** uses **passwordless** shared admin (`admin`, **Enter admin demo**) and **`AIFACTORY_DEMO_READONLY=1`** in `.env`.

Visitors **cannot** change the demo password, save Settings, run factory backup/restore, or manage admin users. See [[Public-Demo]].

---

## First admin password

| Situation | Behavior |
|-----------|----------|
| Empty `data/` volume | `entrypoint.sh` runs bootstrap |
| TTY / `run.sh` | Interactive password prompt (min 8 chars) |
| `docker compose up -d` | Random password → `data/secrets/bootstrap_admin.txt` |
| **Never in prod** | `AIFACTORY_DEV_BOOTSTRAP_PASSWORD` |
| **Public demo only** | Passwordless `admin` on magic-ai-factory.com — not for self-hosted |

Rotate after first login on **your** instance: **Admin → Users** (super_admin). **Disabled on public demo.**

## HTTP hardening

| Control | Default |
|---------|---------|
| CSRF on cookie sessions | `AIFACTORY_CSRF_PROTECT=1` |
| Firewall manager | Rate limits; full deny when `AIFACTORY_FIREWALL_ENFORCE=1` |
| CSP | `AIFACTORY_ENABLE_DEFAULT_CSP=1` |
| Sandbox | `AIFACTORY_SANDBOX_REQUIRE_CONTAINER=1` |
| JWT | Persistent `data/secrets/jwt_secret.key` |
| Public demo | `AIFACTORY_DEMO_READONLY=1` on shared demo host |

## LLM keys

Not in compose `environment:` — use `.env`, `data/secrets/llm/*`, or `docker-compose.secrets.yml`.

[`docs/security-secrets.md`](https://github.com/alexar76/aicom/blob/main/docs/security-secrets.md)

## Factory backup / restore

Self-hosted **admin+** only. Full snapshot replace — see [[Owner-Guide]] and Settings. **Blocked when `AIFACTORY_DEMO_READONLY=1`.**

## Audit chain

Tamper-evident logs: `data/logs/audit/audit-*.jsonl` (hash chain per line).

## Sandbox

Preview runs in isolated Docker network when enabled. **Sandbox start blocked on public demo.**

## CI security tests

```bash
scripts/run_security_benchmark.sh
```

## Git / Gitea credentials (operators)

**Never** put a Personal Access Token in `git remote` URL — it lands in `.git/config` (plain text, often synced/backed up).

| Do | Don't |
|----|-------|
| `git remote set-url origin https://github.com/alexar76/aicom.git` | `http://Superowner:TOKEN@203.0.113.10/...` |
| `git credential` helper (Keychain / `~/.git-credentials` mode **600**) | Token in URL, shell history, chat screenshots |
| `./scripts/setup-gitea-git-auth.sh` — strip embedded creds, keep same token | Committing `.git/config` with secrets |

```bash
# One-time fix (keeps existing token, moves it to credential store)
./scripts/setup-gitea-git-auth.sh

# Audit only
./scripts/setup-gitea-git-auth.sh --check
```

**macOS:** `git config --global credential.helper osxkeychain`  
**Linux:** `git config --global credential.helper 'store --file ~/.git-credentials'` && `chmod 600 ~/.git-credentials`

Wiki push (`./scripts/push-gitea-wiki.sh`) uses the same helper — no token in clone URL.

**Long-term:** Gitea behind **HTTPS** (nginx/caddy + Let's Encrypt). HTTP + Basic auth is sniffable on the wire even with a clean remote URL.
