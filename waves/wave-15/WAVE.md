# Wave 15

**Status:** Finished and merged
**Pull request:** [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225), merged 2026-12-17 as `0fad55bc`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.4-b | Browse reminders for identified shop visitors | M | Done | [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225) `0fad55bc` |
| v1.4-c | WordPress plugin, WooCommerce abandoned cart, follow-up series for store events | L | Done | [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225) `0fad55bc` |
| v1.4-e | Meta's optimised marketing delivery | M | Done | [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225) `0fad55bc` |
| v1.4-i | Automatic best-customer segments | M | Done | [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225) `0fad55bc` |
| v1.4-q | Two-step login: required for the team, and codes by email | M | Done | [#225](https://github.com/BodhinoxConnect/bodhinox_chat/pull/225) `0fad55bc` |

## What was built

### v1.4-b: Browse reminders for identified shop visitors
- **Closes:** browse reminders.
- **Built:** A known shop customer who views products but adds nothing gets one "still interested?" message after a delay (default 2 hours); at most one per contact per 7 days; none if a cart or order exists. Tables `shop_product_views` and **`contact_nudges` (owned here)**. Public view endpoint that ignores anonymous visitors. Job `commerce.browse_reminder`.
- **Switch:** `BROWSE_REMINDER_ENABLED`.

### v1.4-c: WordPress plugin, WooCommerce abandoned cart, follow-up series for store events
- **Closes:** WordPress plugin; WooCommerce abandoned cart; series for connected stores.
- **Built:** Plugin `integrations/wordpress/bodhinox-connect` (the one WordPress plugin for the project): creates the order webhooks itself, captures checkout phone and a WhatsApp opt-in box, posts a signed cart snapshot with a recovery URL, stamps the cart token on the order. Server: `POST /api/integrations/woocommerce/cart/[storeId]` mapped to a `checkout_abandoned` event; the recovery URL must be on the store's own host.
- **Switch:** `WOOCOMMERCE_CART_ENABLED`.

### v1.4-e: Meta's optimised marketing delivery
- **Closes:** Marketing Messages API route.
- **Built:** Per number, an admin switches marketing templates to `POST /{phone-number-id}/marketing_messages`. One decision function (number setting, category MARKETING, switch, WABA onboarded). The route is stored on the message. A definite "not onboarded" rejection flips the cached state, alerts, and may retry the same intent on the normal route through V1-D's classifier; timeouts stay unclear.
- **Switch:** `WHATSAPP_MARKETING_API_ENABLED`.

### v1.4-i: Automatic best-customer segments
- **Closes:** automatic best-customer groups with campaign ideas.
- **Built:** Table `contact_purchase_stats` with recency, frequency and spend scores and a group (Champions, Loyal, New, Promising, At risk, Can't lose, Lost, Big spenders). Quintiles within a workspace of 50+ buyers, fixed thresholds otherwise. Nightly job `commerce.rfm_refresh`, plus a single-contact refresh on order settle or refund. Segment condition `shop_rfm`; read-only cards with counts and static campaign ideas.
- **Switch:** `RFM_SEGMENTS_ENABLED`.

### v1.4-q: Two-step login: required for the team, and codes by email
- **Closes:** force two-step login for the team; code by email.
- **Built:** Owner setting "Require two-step login for everyone" with a 7-day grace period; members without it get only an enrolment session. A second method: a 6-digit emailed code (10 minutes, 5 attempts). Table `auth_mfa_challenges`; `auth_mfa_factors.kind`. Enforced at session issue, tenant switch and Google sign-in. The owner must enrol first.
- **Switch:** `MFA_TEAM_ENFORCEMENT_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
