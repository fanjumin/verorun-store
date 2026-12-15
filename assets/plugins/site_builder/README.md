# AI Site Builder (`site_builder`)

> LLM-driven website builder: prompt templates per industry (corporate /
> e-commerce / landing), site tasks, unified design tokens, visual block
> editor, design candidates, style presets, and version history.

- **Identifier:** `site_builder`
- **Version:** 2.21.0
- **Category:** content
- **Menu group:** System → AI Site Builder
- **Min app version:** 0.10.0
- **Compatible editions:** enterprise, standard, minipro
- **Agent role:** `builder`
- **Python deps:** none
- **PG schema:** `site_builder` (dedicated schema in the main app DB)
- **Boundary:** [`SITE_BUILDER_BOUNDARY.md`](docs/SITE_BUILDER_BOUNDARY.md) — layout / theme / render only

---

## Core Features

### 1. Prompt templates
- `site_builder_prompts` table.
- `GET/POST /prompts`, `GET/PUT/DELETE /prompts/<id>`.
- `GET /prompts/<identifier>`.

### 2. Site tasks
- `site_builder_tasks` table.
- `POST /execute` — run task.
- `GET /tasks`, `GET /tasks/<id>`.

### 3. Engine (`engine.py`, ~55 KB)
- LLM-driven page generation.

### 4. Block system (`block_schemas.py`, ~31 KB)
- `GET /api/block-params`.
- `POST /api/draft/update-block`, `update-block-order`, `delete-block`,
  `add-block`, `update-tokens`, `upload-image`.

### 5. Design tokens
- `POST /api/draft/update-tokens`.
- `site_settings.tokens` capability.

### 6. Design candidates / style presets
- `POST /design-candidates`, `POST /design-candidates/apply`.
- `GET /style-presets`, `GET /style-presets/<id>`,
  `POST /style-presets/<id>/apply`.

### 7. Site analyzer (`site_analyzer/`, 24 modules)
- Crawl / paste / URL inputs; `mode=url` depth 1/2/3 → 1/6/14 pages.
- `site_analyzer.analyze` capability; results write to draft only.

### 8. Preview / publish
- `POST /preview`, `GET /preview-static/<filename>`,
  `GET /preview-site`.
- `POST /publish`, `GET /publish-checklist`.
- `POST /modify`, `GET /draft-data`.

### 9. Wizard
- `GET/POST /wizard/brief`.

### 10. Version history
- `GET /versions`, `GET /versions/<id>`, `POST /versions/<id>/restore`.

### 11. Page management
- `GET/POST /pages`, `PUT /pages/<id>`.
- `GET /page-summary/<page>`.

### 12. Theme library (WP theme packs, v2.18+)
- Upload a WordPress theme zip (≤30MB) and statically parse it into a
  **declarative theme pack**: 9 visual token sections + part variants +
  whitelisted assets + fidelity score (capped at 75).
- PHP is never executed; packs carry no templates; assets live under
  `data/themes/` (never committed to Git).
- `GET /themes`, `GET /themes/<id>`, `POST /themes/import`,
  `POST /themes/<id>/activate`, `POST /themes/rollback`,
  `DELETE /themes/<id>`, `GET /themes/<id>/files`,
  `POST /themes/<id>/restore/<label>`.
- Workbench entry: Site Settings → Theme Library.
- Since v2.19: pluggable theme adapters (Avada first), static WP `.php` → Jinja
  compilation, theme motion extraction, full-package visual takeover, and
  per-page template overrides — all gated, builtin rendering by default.

### 13. MCP toolset (v2.20+)
- `tools/mcp_server.py`, stdio JSON-RPC: **20 tools**, 11 read / 9 write.
- `sb_capabilities` is the machine-readable cold-start manifest;
  `SB_MCP_READONLY=1` hides and rejects all write tools.
- HTTP admin UI and MCP write the same draft via shared kernel ops.

### 14. Boundary governance
- Only four render data sources: page itself, design tokens, read-only CMS,
  embedded finished fragments. Cross-plugin = link / embed / read-only only.
- Enforced by `tests/test_boundary.py`, `boundary_rules.json`, `plugin.json`
  boundary declaration, and publish pre-check. See the boundary spec above.

---

## At a glance

| Area | Value |
|---|---|
| Storage | PG schema `site_builder`, **11 tables** (4 core + 7 migration-created) |
| Blueprints | **7** — `/admin/site-builder`, `/themes`, `/admin/site-settings`, `/admin/site-analyzer`, public, `/site`, chat |
| HTTP endpoints | **105 URL rules** (live inventory: `/api/capability-overview`) |
| MCP tools | **20** (stdio; `SB_MCP_READONLY=1` for read-only) |
| Engine | `engine.py` (~55 KB) |
| Block schemas | `block_schemas.py` (~31 KB) |
| Analyzer | `site_analyzer/` — 24 modules; `profiler.py` ~27 KB |
| Admin UI | `admin_site_builder.html` (~140 KB) + `ai_site_preview.html` (~32 KB) |
| Python deps | none |
| Permissions | admin:access, database:write, network:request, file:write |
| Capabilities | site_builder.build, site_builder.publish, site_settings.tokens, site_analyzer.analyze |
| Hooks provided | site_builder.build, site_builder.publish, site_settings.tokens, site_analyzer.analyze |
| Dashboard | total_tasks / completed_tasks / total_prompts / total_analyses |

### 11 tables

| Table | Purpose |
|---|---|
| `site_builder_prompts` | Prompt templates |
| `site_builder_tasks` | Site tasks |
| `design_tokens` | Unified design tokens (published + draft) |
| `site_versions` | Site snapshots / rollback |
| `schema_migrations` | Applied migration ledger |
| `sb_pages` | Page tree, paths, navigation, blocks |
| `sb_contact_leads` | Contact-form leads |
| `sb_style_analyses` | Website analysis records |
| `sb_style_templates` | Named analysis style templates |
| `sb_themes` | Declarative theme packs |
| `sb_theme_versions` | Theme-pack snapshots |

### Config (3 items)

| Key | Default | Purpose |
|---|---|---|
| `schema` | site_builder | Schema name |
| `internal_base_url_env` | MAIN_SITE_INTERNAL_URL | Internal site URL env |
| `internal_token_env` | INTERNAL_SERVICE_TOKEN | Internal service token env |

---

## Five-minute quick start

1. Enable — auto-creates tables.
2. Open **System → AI Site Builder**.
3. Run wizard/brief or pick a prompt template.
4. Tweak layout / design tokens / upload images in block editor.
5. Preview → publish.

---

## Documents

| Document | Audience | Location |
|---|---|---|
| This file | Ops / marketing / site builders | `README.md` |
| Technical whitepaper | Developers | [`docs/whitepaper.md`](docs/whitepaper.md) |
| User guide / operation manual | Users | [`docs/user-guide.md`](docs/user-guide.md) |
| Changelog | All | [`CHANGELOG.md`](CHANGELOG.md) |
