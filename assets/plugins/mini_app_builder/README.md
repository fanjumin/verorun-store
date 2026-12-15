# Mini App Builder (`mini_app_builder`)

> Natural-language & template mini-program generation, multi-platform code
> output (WeChat / Douyin / Telegram / LINE / WhatsApp Flows /
> Facebook WebView+Canvas+Instant Game), built-in WeChat & Douyin mini-shop
> page sets, developer-account management, preview / download / deploy /
> publish. Merges `dev_accounts`.

- **Identifier:** `mini_app_builder`
- **Version:** 2.15.0
- **Category:** tools
- **Menu group:** System → Mini Apps
- **Min app version:** 0.10.0
- **Compatible editions:** enterprise, standard, minipro
- **Agent role:** `builder`
- **Depends on:** `oauth_config>=1.0.0`
- **Replaces:** `dev_accounts`
- **Python deps:** none

> **v2.15.0 highlights:** dual-platform (WeChat / Douyin) mini-shop templates
> (13 pages) with platform proxies; main-package / sub-package split;
> subscription-message template IDs; business-context injection for chat
> (product / order scoped); extended platform aliases (`tg`, `liff`).
> See [`CHANGELOG.md`](CHANGELOG.md) for details.

---

## Core Features

### 1. AppSpec planning (`mini_app/spec/` + `plan_service.py`)
- Natural language → AppSpec (18 components, 4 hard limits).
- `POST /admin/mini-app/plan` creates a draft;
  `PATCH /versions/<id>/plan` supports NL edits / direct replace / undo.
- Templates: brand, shop, service, community, news, event, education
  (7 business templates).

### 2. Multi-platform output & mini-shop templates
(`mini_app/generators/` + `templates/`)
- 6 platforms: WeChat, Douyin, Telegram, LINE, WhatsApp, Facebook.
- WeChat / Douyin ship a 13-page mini-shop page set: `home`, `page`
  (content detail), `products`, `product`, `cart`, `checkout`, `order`,
  `order-detail`, `address`, `coupons`, `wishlist`, `chat`, `profile`.
- Only tab pages stay in the main package; non-tab sub-pages go into a
  sub-package (`pages-sub`), with jump paths rewritten automatically.
- `telegram` / `line` render via `web`; `toutiao`→`douyin`, `tg`→`telegram`,
  `liff`→`line`; unknown platforms are rejected.
- Facebook supports `webview` / `canvas` / `instant_game` surfaces.
- WhatsApp renders via Flows + publisher (≤10 screens; no JS / third-party
  payment / maps).

### 3. Platform service layer (`mini_app/platforms/`)
- 6 official API clients + `token_cache` + `registry`.
- Credential fields, extra fields, capabilities, limits and connectivity
  checks are declared centrally in the registry.
- Connectivity checks never fake success: failure is failure.

### 4. Generate / build / preview / deploy
- `POST /generate` (async, requires a project), `GET /status/<task_id>`.
- `POST /deploy/<platform>`, `POST /deploy-all`.
- `GET /preview/<version_id>` static preview.
- `output_base=workspace/mini_apps`, `max_concurrent_tasks=5`.

### 5. Projects & versions
- `GET/POST /projects`, `GET/DELETE /projects/<id>`,
  `GET /projects/<id>/versions`.
- Version download: `GET /versions/<vid>/download/<platform>` (GET supports
  `?token=`).
- Drafts do not consume a formal version number; versions keep a plan
  revision history (last 20 revisions).

### 6. Publish center (`submodules/publish`)
- `GET /publish/`, `POST /<platform>/upload`, `POST /<platform>/audit`,
  `POST /<platform>/review-kit`, `POST /whatsapp/flow`,
  `POST /facebook/publish`, `GET /publish/status`, `GET /publish/logs`.
- Final submission still requires human confirmation; MCP exposes no
  upload / submit_audit.

### 7. Developer accounts & API keys
- `/admin/mini-app/accounts`: 5 routes (list / create / update / delete /
  test).
- `/admin/mini-app/developer`: 3 routes (list / issue / revoke).
- Credentials are encrypted at rest; key from `MINI_APP_ENCRYPTION_KEY`.

### 8. Mini-program public API (`public_api.py` 42 + login blueprint 2)
- Login: `/api/v1/mini-program/auth` (Douyin / WeChat / Telegram / LINE,
  2 routes).
- Runtime `/api/v1/mini-program`:
  - Chat / knowledge: `/chat/stream`, `/chat/send`, `/chat/history`,
    `/chat/escalate`, `/knowledge/search`.
  - Site / user: `/site/info`, `/site/pages`, `/site/page/<slug>`,
    `/user/profile`.
  - Shop: products, SKUs, recommend, addresses, quote, cart, checkout,
    orders, after-sales, logistics, pay (including prepare and dev stub).
  - Reviews, coupons, wishlist, tracking ingest.
- Static hosting: `/mini-app/host/<path>` read-only hosting of generated
  artifacts (with path-traversal protection).

### 9. MCP Server (17 tools)
`ma_list_projects`, `ma_get_version`, `ma_plan_generate`, `ma_plan_patch`,
`ma_build`, `ma_task_status`, `ma_list_versions`, `ma_publish_status`,
`ma_accounts_status`, `ma_platform_limits`, `ma_account_test`,
`ma_content_check`, `ma_subscribe_send`, `ma_customer_msg_send`,
`ma_qrcode_get`, `ma_shortlink_create`, `ma_webhook_set`.

---

## At a glance

| Area | Value |
|---|---|
| Storage | PG schema `mini_app_builder` (core 3 tables + accounts / meta / sessions / publish logs); platform identity mapping in `platform_users` |
| Admin blueprint | `/admin/mini-app` (20 routes) |
| Publish center | `/admin/mini-app/publish` (8 routes) |
| Accounts / dev tools | 5 + 3 routes |
| Mini-program side | login 2 + runtime 41 + static host 1 |
| Platforms | WeChat / Douyin / Telegram / LINE / WhatsApp / Facebook |
| AppSpec components | 18, with 4 hard limits |
| Templates | 7 business templates + WeChat / Douyin 13-page mini-shop set |
| Admin UI | `mini_apps.html`, `admin_publish.html`, `admin_devaccounts.html` |
| Python deps | none |
| Permissions | admin:access, database:write, network:request, file:write, crypto:encrypt |
| Capabilities | 13 (plan / generate / build / deploy / preview / content_check / notify / qrcode / webhook / whatsapp_flow / flow_publish / facebook_surface / facebook_publish) |
| Hooks provided | 8 (declared, not bound) |
| Hooks listened | `site.created`, `brand.updated` (declared, not bound) |
| Dashboard | total_accounts, active_accounts, total_projects, total_versions |

### Data tables

| Table | Purpose |
|---|---|
| `mini_app_projects` | Mini-app projects (incl. `fb_surface`) |
| `mini_app_versions` | Project versions (plan / spec / build status / 3D version fields) |
| `mini_app_sessions` | Mini-app sessions |
| `dev_accounts` | Developer platform accounts (encrypted credentials) |
| `schema_meta` | Schema version metadata |
| `publish_logs` | Publish operation logs (v2.4.0) |
| `platform_users.platform_user_mappings` | Platform identity → main `user_id` mapping |

> Note: the code accesses these through the main DB pool plus
> `SET search_path TO mini_app_builder, platform_users, public` (`db.py`);
> older comments calling it an "independent database" are stale.

### Config (5 items)

| Key | Default | Purpose |
|---|---|---|
| `output_base` | workspace/mini_apps | Generated code output dir |
| `task_ttl_seconds` | 3600 | Task TTL |
| `max_concurrent_tasks` | 5 | Max concurrent tasks |
| `ai_generation_enabled` | true | AI generation switch |
| `encryption_key_env` | MINI_APP_ENCRYPTION_KEY | Credential encryption key env |

---

## Five-minute quick start

1. Enable — auto-creates tables, depends on oauth_config.
2. Set env `MINI_APP_ENCRYPTION_KEY`.
3. Open **System → Mini Apps**, configure platform developer accounts.
4. Describe requirement in natural language (or pick a template) →
   `POST /plan`.
5. Preview, then `POST /generate` / `POST /deploy/<platform>`; publish via
   `/publish` upload + audit.

---

## Documents

| Document | Audience | Location |
|---|---|---|
| This file | Developers / ops | `README.md` |
| Technical whitepaper | Developers | [`docs/whitepaper.md`](docs/whitepaper.md) |
| User guide / operation manual | Ops | [`docs/user-guide.md`](docs/user-guide.md) |
| Agent call manual | Sub-agents | [`MANUAL.md`](MANUAL.md) |
| SDK reference | Frontend / integration devs | [`docs/sdk-reference.md`](docs/sdk-reference.md) |
| mini-shop guide | Shop developers | [`docs/mini-shop.md`](docs/mini-shop.md) |
| Changelog | All | [`CHANGELOG.md`](CHANGELOG.md) |
