# Wave 49

**Status:** Finished and merged
**Pull request:** [#268](https://github.com/BodhinoxConnect/bodhinox_chat/pull/268), merged 2026-12-23 as `a9c521ac`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v3.1-f | Cash-on-delivery: reminder, automatic cancel, order tags | M | Done | [#268](https://github.com/BodhinoxConnect/bodhinox_chat/pull/268) `a9c521ac` |
| v3.2-c | API keys: expiry, renewal, short-lived tokens | S | Done | [#268](https://github.com/BodhinoxConnect/bodhinox_chat/pull/268) `a9c521ac` |
| v3.2-d | Richer webhooks: comments, and where the chat came from | S | Done | [#268](https://github.com/BodhinoxConnect/bodhinox_chat/pull/268) `a9c521ac` |

## What was built

### v3.1-f: Cash-on-delivery: reminder, automatic cancel, order tags
- **Closes:** V3 "Confirm cash-on-delivery orders".
- **Built:** In `src/lib/commerce/cart-followup-jobs.ts`: if the customer does not answer the confirm question, one reminder after an owner-set gap (a utility template, since the window may be closed). If still unanswered after a second gap, the order is tagged `cod_unconfirmed`, and only if the owner turned on auto-cancel it is cancelled: own-shop orders through the order code, WooCommerce through `cod-writeback.ts`.
- **Switch:** `COD_FOLLOWUP_ENABLED`.

### v3.2-c: API keys: expiry, renewal, short-lived tokens
- **Closes:** V3 "API keys with permissions and expiry".
- **Built:** The key screen gets an expiry date field (the server already accepts one in `src/app/api/account/api-keys/route.ts`), a reminder alert 7 days before expiry, and "Renew": a new secret is made and the old one keeps working for 24 hours, then stops. A new endpoint exchanges a key for a token that lasts 15 minutes and carries the same or fewer scopes, for use in browsers and mobile apps.
- **Switch:** `API_KEY_EXPIRY_ENABLED`.

### v3.2-d: Richer webhooks: comments, and where the chat came from
- **Closes:** V3 "Webhooks to your software", "Know which ad a chat came from and start a flow".
- **Built:** New event `instagram.comment_received` in `src/lib/webhooks/events.ts` (ids, post id and the text only for endpoints that opted in to content, like `message.received`). `conversation.created` and `message.received` gain a `source` object: ad id and name (`src/lib/meta-ads/referrals.ts`), product id (v3.0-h), chat link id (`chat_link_attributions`). The same `source` appears on the conversation in the public API.
- **Switch:** `WEBHOOK_SOURCE_ENABLED`.

## Left after release

### What the owner must do or decide

1. **COD follow-up:** have the COD confirmation UTILITY template approved and chosen in each workspace first.
2. **Automatic cancel with WooCommerce:** the plugin's PHP for this has not been run anywhere. Install plugin **1.4.0** on a WordPress test site and pass the check in `integrations/wordpress/README.md`, then update each shop. Tell shops to change the order status in WooCommerce when they ship: an order still in Processing there can be cancelled.
3. **API keys:** after turning it on, do the check in `docs/deployment/railway.md` in an internal workspace: create, renew, get a token, revoke. The new screen parts have not been opened in a real browser.
4. **Webhooks:** before turning it on, tell customers whose software refuses unknown fields that two existing webhooks gain a `source` key.

### Known limits

- **v3.1-f:** an order already delivered, paid or cancelled while the question was open also gets the tag `cod_unconfirmed`; its history says why it was not cancelled. Saving tags from an order page loaded before the job ran can remove the automatic tag. A Yes tapped while the WooCommerce cancel is still being tried stops further tries, but is recorded only as a late answer for staff. A WooCommerce order that anything changed after the question, also another plugin, keeps its status and is only tagged.
- **v3.2-c:** a token made with a secret that a second renewal replaces works until its own end, 15 minutes at most. The audit entry `api_key.renewed` always says 24 hours, even when the old secret ends sooner. The ended secret's hash stays in the row until the next renewal. `/api/v1` sends no CORS headers, so a web page on another site cannot use tokens.
- **v3.2-d:** an Instagram account connected through Facebook or Unified Login sends no comment webhooks until its username is stored. On these accounts a comment that Meta sends without a username is not sent either. After the business renames its Instagram account, its own replies can still be sent until the daily health check stores the new name. `product_id` needs `PRODUCT_INQUIRY_ENABLED` and `chat_link_id` needs `CHAT_SOURCE_TRACKING_ENABLED`. The raw Instagram receipt keeps the comment text for up to 7 days, and contact erasure does not remove it (already so before).
- **Existing gap, needs its own small fix:** on a Unified Login account with no stored username, automatic comment hiding could hide the business's own replies (`ownCommentsKnown()` covers only `facebook_page`).

Full results: [wave-49-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-49-results.md)
