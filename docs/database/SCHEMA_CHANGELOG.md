# Database Schema Changelog

## 2026-12-04 / 2026-12-08 – payment_intents

**Created by:** Grok (architecture & implementation lead)  
**Migration:** `migrations/0002_payment_intents.sql`  
**Applied to remote D1 (`market-db`) on:** 2026-12-08

### Added
- Table `payment_intents` for signed payment links (bot → site) and idempotent gateway callbacks.
- Columns: id, phone, plan_code, amount, currency, source, status, gateway, authority, gateway_ref, nonce, expires_at, meta_json, created_at, updated_at, paid_at
- Indexes: phone, status, created_at
- Unique indexes: authority (partial), nonce

### Purpose
- Support 2-minute signed payment links from Telegram bot
- Prevent double activation of plans (idempotent callback handling)
- Server-side price verification only

### Notes
- Fully idempotent (safe to re-run)
- Related docs: `docs/PAYMENT_INTENT_AND_SIGNED_LINK_v1.md`, `docs/SHARED_PAYMENT_FLOW_v1.md`
- Designed and documented by Grok on 2026-12-04; applied to remote database by Reza on 2026-12-08

---

## v2 – 2026-11-13

### Changes from v1

**user_profiles**
- Added `reputation_score` (INTEGER, default 80)
- Added `badges_json` (TEXT, default '[]')

**penalties** (major upgrade)
- Added `order_id`
- Added `reason_code`
- Added `severity` (light | medium | heavy | critical)
- Added `reputation_deduction`
- Added `restriction_hours`
- Added `block_requests`
- Added `is_active`
- Added `applied_by` and `admin_id` + `admin_note`

**users.status**
- Documented new values: active | restricted | suspended | banned

**product_review_queue.status**
- Added `needs_edit` status

**orders.status**
- Added `refunded` status

**New Indexes**
- idx_penalties_user
- idx_penalties_restriction
- idx_user_profiles_reputation

### Notes
- All previous tables and columns remain intact.
- Schema is still fully idempotent.
- JSON structures are documented in `json_structures_v1.md`.
- Design documents for each system are in the `/docs` folder.
