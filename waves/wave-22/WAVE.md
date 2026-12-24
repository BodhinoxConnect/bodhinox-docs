# Wave 22

**Status:** Finished and merged
**Pull request:** [#232](https://github.com/BodhinoxConnect/bodhinox_chat/pull/232), merged 2026-12-18 as `07af97fa`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-g | AI sales agent takes the order | L | Done | [#232](https://github.com/BodhinoxConnect/bodhinox_chat/pull/232) `07af97fa` |
| v2.1-j | Log WhatsApp calls into the CRM | S | Done | [#232](https://github.com/BodhinoxConnect/bodhinox_chat/pull/232) `07af97fa` |

## What was built

### v1.5-g: AI sales agent takes the order
- **Closes:** AI takes orders: payment link, branch stock, one follow-up.
- **Built:** Action `payment_link`: a draft order through the manual-order path (so pricing, tax and stock holds follow normal rules), then a Razorpay link with an AI reference prefix. An unknown create is left for reconciliation and the chat is handed to a person. Above the owner's value limit, or without Razorpay, the checkout link is sent instead. Per-branch availability in the product context.
- **Switch:** `AI_ORDER_TAKING_ENABLED` (payment links separately off by default).

### v2.1-j: Log WhatsApp calls into the CRM
- **Closes:** log calls into the CRM.
- **Built:** When a call ends, queue one `call_log` and write a call activity through the adapter (HubSpot call, Zoho Calls, Salesforce Task, LeadSquared activity). Per-connection "Log calls" switch. Recording links off by default.
- **Switch:** none of its own (needs calling on, a CRM switch and the per-connection switch).

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
