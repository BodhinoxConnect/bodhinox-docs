# Wave 16

**Status:** Finished and merged
**Pull request:** [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226), merged 2026-12-17 as `002e5535`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.4-d | Cash-on-delivery confirm buttons for WooCommerce orders | M | Done | [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226) `002e5535` |
| v1.4-j | Win-back messages and reorder reminders for store orders | M | Done | [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226) `002e5535` |
| v1.4-l | A/B test campaign messages | M | Done | [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226) `002e5535` |
| v1.4-r | Two-step codes on WhatsApp and an owner-managed phone list | S | Done | [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226) `002e5535` |
| v1.4-s | Allow logins only from chosen IP addresses | S | Done | [#226](https://github.com/BodhinoxConnect/bodhinox_chat/pull/226) `002e5535` |

## What was built

### v1.4-d: Cash-on-delivery confirm buttons for WooCommerce orders
- **Closes:** COD confirm for WooCommerce orders.
- **Built:** A WooCommerce COD order (a real order row from v1.2-a) starts the existing COD confirmation. Outside the 24-hour window a utility template with two quick-reply buttons carries the per-order payloads. The answer is written back to WooCommerce as an order note (and optionally a status) through a signed plugin route, with retry.
- **Switch:** `WOOCOMMERCE_COD_CONFIRM_ENABLED`.

### v1.4-j: Win-back messages and reorder reminders for store orders
- **Closes:** win-back; reorder timing for Shopify and WooCommerce orders.
- **Built:** Setting "send a win-back message N days after the last order" with a marketing template and optional coupon (v1.4-a's helper). Daily scan over `contact_purchase_stats`, one send per contact and last order, ledger in `contact_nudges`, one win-back per 90 days. For store orders, `external_reorder_after_days` schedules the existing repeat-purchase notice after fulfilment.
- **Switch:** `WINBACK_REMINDERS_ENABLED`.

### v1.4-l: A/B test campaign messages
- **Closes:** A/B test of campaign messages with results per version.
- **Built:** Table `broadcast_variants` and `broadcast_recipients.variant_id`. Each recipient is assigned by a stable hash, so retries and resume give the same answer. The sender reads the template from the recipient's variant. Per-variant results and sales; a "too few recipients" note under 100. A campaign without variants is unchanged.
- **Switch:** `CAMPAIGN_AB_TEST_ENABLED`.

### v1.4-r: Two-step codes on WhatsApp and an owner-managed phone list
- **Closes:** code by WhatsApp; owner-managed phone numbers.
- **Built:** Table `auth_member_phones` (owner or admin sets each member's login phone; verified by a code). Codes are sent from a Bodhinox-owned number configured by env, using an AUTHENTICATION template. One send per challenge; a failed or unclear send shows "not delivered, use another method".
- **Switch:** `MFA_WHATSAPP_CODE_ENABLED` (also needs the `SYSTEM_WHATSAPP_*` settings).

### v1.4-s: Allow logins only from chosen IP addresses
- **Closes:** IP allowlist.
- **Built:** Up to 50 addresses or ranges per workspace (`account_ip_allowlist`). Checked at sign-in, tenant switch, token refresh and on every request (60-second cache). Optional "also apply to API keys". The owner cannot save a list that excludes their current IP. Platform break-glass action.
- **Switch:** `IP_ALLOWLIST_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
