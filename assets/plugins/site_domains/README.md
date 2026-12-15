# Site Domains (`site_domains`)

> Subdomain / Nginx / Caddy configuration manager. Manage sub-sites, bind
> service ports, generate Nginx configs, and run Caddy health checks.

- **Identifier:** `site_domains`
- **Version:** 1.5.3
- **Category:** system
- **Menu group:** System → Site Domains
- **Min app version:** 0.10.0
- **Compatible editions:** enterprise, standard, pro, finance, minipro
- **Agent role:** `builder`
- **Python deps:** none

---

## Core Features

### 1. Sub-site management
- Menu: **System → Site Domains**.
- Admin UI: `templates/admin_sitedomains.html` (13.2 KB).

### 2. Port binding
- Bind a site to a local service port.

### 3. Nginx config generation
- `site.domain.nginx.config` capability — reverse-proxy config.

### 4. Caddy health check
- `GET /check` (`routes.py`, 2.9 KB).
- `caddy_endpoint=/internal/caddy/check`.

### 5. Domain whitelist
- `allowed_domains_pattern` — e.g. `*.your-domain.com`.

---

## At a glance

| Area | Value |
|---|---|
| Admin UI | `templates/admin_sitedomains.html` (13.2 KB) |
| Blueprint | `/internal/caddy` (`routes.py`, 2.9 KB) |
| HTTP endpoints | 1 (Caddy `/check`) |
| Python deps | none |
| Permissions | api:read, network:request |
| Capabilities | site.domain.manage, site.domain.nginx.config |
| Hooks | none |

### Config (2 items)

| Key | Default | Purpose |
|---|---|---|
| `caddy_endpoint` | /internal/caddy/check | Caddy check path |
| `allowed_domains_pattern` | empty | Domain whitelist (empty = unrestricted) |

---

## Five-minute quick start

1. Enable.
2. Open **System → Site Domains**.
3. Add sub-site → bind port.
4. Generate Nginx config → deploy.
5. Caddy auto health-checks.

---

## Documents

| Document | Audience | Location |
|---|---|---|
| This file | Ops / DevOps | `README.md` |
| Technical whitepaper | Developers | [`docs/whitepaper.md`](docs/whitepaper.md) |
| User guide / operation manual | Ops | [`docs/user-guide.md`](docs/user-guide.md) |
| Changelog | All | [`CHANGELOG.md`](CHANGELOG.md) |
