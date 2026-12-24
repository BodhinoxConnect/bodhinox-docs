# Wave 21

**Status:** Finished and merged
**Pull request:** [#231](https://github.com/BodhinoxConnect/bodhinox_chat/pull/231), merged 2026-12-18 as `86811971`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-f | AI sells from the catalogue: product cards and a filled cart link | M | Done | [#231](https://github.com/BodhinoxConnect/bodhinox_chat/pull/231) `86811971` |
| v2.1-i | Log chats and AI summaries into the CRM | M | Done | [#231](https://github.com/BodhinoxConnect/bodhinox_chat/pull/231) `86811971` |
| v2.1-k | Use WhatsApp from the CRM: open-chat links and recipes | S | Done | [#231](https://github.com/BodhinoxConnect/bodhinox_chat/pull/231) `86811971` |

## What was built

### v1.5-f: AI sells from the catalogue: product cards and a filled cart link
- **Closes:** AI sells from the catalogue; product recommending.
- **Built:** Actions `products` (WhatsApp product cards through the existing commerce sender with an intent key) and `cart_link` (a storefront session pre-filled with the discussed lines, id derived from the inbound message so a replay returns the same cart). Refusals fall back to text with a link. Shopify-sourced products get a Shopify cart permalink.
- **Switch:** `AI_SELLING_ENABLED`.

### v2.1-i: Log chats and AI summaries into the CRM
- **Closes:** log chats into the CRM; push AI summaries.
- **Built:** Two per-connection switches. On resolve, one job is queued in the same transaction; the worker builds the transcript (text only, no internal notes, capped at 200 messages or 12,000 characters, link back to the chat) and writes one note through `dispatchOnce`. A re-resolved chat logs only new messages. On AI hand-over, the stored summary is posted as a note. "Send again" for unknown or failed rows.
- **Switch:** `CRM_CHAT_LOG_ENABLED` (platform-wide, on top of the per-connection switches).

### v2.1-k: Use WhatsApp from the CRM: open-chat links and recipes
- **Closes:** chat from inside the CRM (the buildable part).
- **Built:** Signed-in route `/inbox/open?phone=…` opens the contact's latest visible chat, or the new-message dialog. When a contact is linked in the CRM, write a "Bodhinox chat" URL field on the record. Documented recipes for sending from each CRM through the existing public API (which already sends a template by phone, so no API change is expected).
- **Switch:** none for the route; the field write is a per-connection option.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
