# taylr-infra

Infrastructure and operations for **[auth.taylr.space](https://auth.taylr.space)**, the Alliance Auth instance for our EVE Online corp.

![status](https://img.shields.io/badge/Alliance%20Auth-v5.5.0-blue) ![host](https://img.shields.io/badge/host-AWS%20EC2%20t3.medium-orange)

## At a glance

| | |
|---|---|
| **Auth** | https://auth.taylr.space |
| **Admin** | https://auth.taylr.space/admin/ |
| **Audit (CorpTools)** | https://auth.taylr.space/audit/ |
| **Landing page** | https://taylr.space (Cloudflare Pages, proxied) |
| **Status alerts** | Discord `#status` |
| **Operator** | Dex ([ownership](docs/ownership.md)) |

## Architecture

```mermaid
flowchart LR
  U[Users] --> NPM[Nginx Proxy Manager :443]
  NPM -->|auth.taylr.space| NG[nginx] --> GU[gunicorn / AA]
  NPM -->|taylr.space| CF[Cloudflare Pages]
  GU --> DB[(MariaDB)]
  GU --> R[(Redis)]
  R --> W[Celery workers]
  B[Celery beat] --> R
```

**Stack:** Ubuntu 26.04 · Docker Compose · Alliance Auth 5.5.0 · CorpTools 3.5.0 · MariaDB 11.8 · Redis 8 · NPM (Let's Encrypt)

## Documentation

| Doc | What's in it |
|---|---|
| [Ownership](docs/ownership.md) | Who owns what, escalation, handover |
| [Operations](docs/operations.md) | Updates, plugins, scheduled jobs, backups |
| [Troubleshooting](docs/troubleshooting.md) | Health checks, logs, common fixes |
| [Decisions](docs/decisions.md) | Why things are the way they are |
| [References](docs/references.md) | Upstream docs and resources |

## Quick start (on the server)

```bash
cd ~/aa-docker
docker compose ps                         # status
docker compose logs --tail 50 <service>   # logs
docker compose restart nginx              # fixes most 502s
```

## Need help?

- **Site down / errors** → Gillen
- **Member access / groups** → Directors
- **Billing / DNS / firewall** → CEO

> ⚠️ Never commit `.env`, `mysql-data/`, `proxy-data/` or `letsencrypt/`. Use `.env.example` for config templates.