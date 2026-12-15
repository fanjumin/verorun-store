# Risk Control (`risk_control`)

> Unified risk-decision engine. Six domains — account, funds, AI resource,
> plugin supply-chain, content compliance, and shop. Millisecond sync
> decisions, canary rollout, fully auditable.

- **Identifier:** `risk_control`
- **Version:** 1.0.1
- **Category:** system
- **Menu group:** Business Center → Risk Dashboard / Rules / Lists / Reviews / Events
- **Min app version:** 0.10.0
- **Compatible editions:** enterprise, standard, pro, research, minipro, edge
- **Agent role:** `ops`
- **Python deps:** `redis` (optional `cryptography` for list / event encryption)

---

## Core Features

### 1. Six risk domains
- **Account**: login / register (`auth.login_success`, `auth.register`).
- **Funds**: refund (`payment.refund_requested`).
- **AI resource**: chat (`ai.chat_started`).
- **Plugin supply-chain**: submission (`plugin.submitted`).
- **Content compliance**: content audit.
- **Shop**: checkout (`shop.checkout`).

### 2. Millisecond sync decision
- `sync_timeout_ms=100`.
- `fallback_decision=pass` / `review`.
- Provides `risk.decision` hook.

### 3. Rule engine
- `risk.rule.manage` capability.
- Canary rollout.

### 4. Lists
- `risk.list.manage` capability.
- Optional encryption.

### 5. Human review
- `risk.review` capability.
- `review_pending` dashboard.

### 6. Device fingerprint (optional third-party)
- `third_party_fp_api` / `third_party_fp_key`.

### 7. Chargeback alert
- `chargeback_webhook_secret`.
- `refund_auto_threshold_fen=10000` (auto-refund under ¥100).

### 8. AI budget
- `ai_budget_daily_fen=0` (0 = unlimited).

### 9. Captcha trigger
- `captcha_threshold=5` failed logins.

### 10. Event archive
- `risk_decisions_archive` table (daily archive in `daily.py`).

---

## At a glance

| Area | Value |
|---|---|
| Storage | PG schema `risk` |
| Python deps | redis (optional cryptography) |
| Permissions | admin:access, network:request, api:write, routes, scheduler, events |
| Capabilities | risk.decision, risk.rule.manage, risk.list.manage, risk.review, risk.monitor |
| Hook provided | risk.decision |
| Hooks listened | payment.refund_requested, auth.login_success, auth.register, ai.chat_started, plugin.submitted, shop.checkout |
| Dashboard | blocked_today / review_pending / chargeback_rate / active_rules |

### Key config

| Key | Default | Purpose |
|---|---|---|
| `sync_timeout_ms` | 100 | Sync decision timeout |
| `fallback_decision` | pass | Fallback action (pass / review) |
| `third_party_fp_api` / `third_party_fp_key` | empty | Device fingerprint service |
| `chargeback_webhook_secret` | empty | Chargeback alert webhook |
| `refund_auto_threshold_fen` | 10000 | Auto-refund threshold (fen) |
| `ai_budget_daily_fen` | 0 | AI daily budget (fen, 0=unlimited) |
| `captcha_threshold` | 5 | Failed logins before captcha |
| `gateway_role_slug` | ops | Bound system role |
| `gateway_module` | risk_control | Gateway module id |

---

## Five-minute quick start

1. Enable — auto-creates tables.
2. Open **Business Center → Risk Dashboard**.
3. Configure rules and lists.
4. Set refund threshold / AI budget / captcha threshold.
5. Business hooks auto-call `risk.decision`.

---

## Documents

| Document | Audience | Location |
|---|---|---|
| This file | Risk / security / ops | `README.md` |
| Technical whitepaper | Developers | [`docs/whitepaper.md`](docs/whitepaper.md) |
| User guide / operation manual | Risk ops | [`docs/user-guide.md`](docs/user-guide.md) |
| Changelog | All | [`CHANGELOG.md`](CHANGELOG.md) |
