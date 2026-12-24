# Wave 23

**Status:** Finished and merged
**Pull request:** [#233](https://github.com/BodhinoxConnect/bodhinox_chat/pull/233), merged 2026-12-18 as `32f99da6`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-h | PayU as a second payment provider | L | Done | [#233](https://github.com/BodhinoxConnect/bodhinox_chat/pull/233) `32f99da6` |
| v1.5-i | Website AI agent, part 1: the AI answers in the website chat | L | Done | [#233](https://github.com/BodhinoxConnect/bodhinox_chat/pull/233) `32f99da6` |

## What was built

### v1.5-h: PayU as a second payment provider
- **Closes:** PayU for payment links.
- **Built:** Starts with a verification step against PayU's current docs and a sandbox. A provider interface in front of the Razorpay module, a PayU implementation, the same link state machine, a verified webhook route that queues a job, the reconcile sweep, and a connect form with a default provider. Payment links only; not WhatsApp Pay.
- **Switch:** `PAYU_ENABLED`.

### v1.5-i: Website AI agent, part 1: the AI answers in the website chat
- **Closes:** AI chat agent on your website.
- **Built:** `webchat` added to agent channels and the picker; `ai_configs.webchat_auto_reply_enabled`. The web chat inbound path calls the AI (removing the "not supported" guard for AI only, when on) with a third sender, `webchat-send.ts`. Rich actions map to chips. Limits: per visitor, per widget, a daily AI cap, message length. Anonymous visitors get public catalogue data only, never orders or bookings.
- **Switch:** `WEBCHAT_AI_ENABLED` plus the per-widget switch.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
