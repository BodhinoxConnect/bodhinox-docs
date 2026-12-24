# Wave 17

**Status:** Finished and merged
**Pull request:** [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227), merged 2026-12-17 as `403fb44a`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.4-f | Custom web address for the shop | L | Done | [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227) `403fb44a` |
| v1.4-k | Shop automation results report | M | Done | [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227) `403fb44a` |
| v1.4-m | A/B test: hold back part of the audience and send the winner | S | Done | [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227) `403fb44a` |
| v1.5-a | Voice notes become text for the team | L | Done | [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227) `403fb44a` |
| v1.5-c | Choose what happens when the AI does not know | S | Done | [#227](https://github.com/BodhinoxConnect/bodhinox_chat/pull/227) `403fb44a` |

## What was built

### v1.4-f: Custom web address for the shop
- **Closes:** your own web address for the shop.
- **Built:** Table `shop_domains` (one per account, unique hostname, TXT verification token, status). The proxy looks up a non-app Host (60-second cache), rewrites to `/s/<handle>/…` and allows only shop paths; anything else is 404. One `shopBaseUrl` helper for all links; old addresses redirect. Job `shop.domain_verify` uses DNS only. A provider interface with a "manual" provider (staff activate in the platform console).
- **Switch:** `SHOP_CUSTOM_DOMAIN_ENABLED`.

### v1.4-k: Shop automation results report
- **Closes:** revenue, spend and recovery rate per shop automation.
- **Built:** Commerce > Insights > Automations: one row per automation (cart step, browse, COD, reorder, win-back, review, store-event rules) with sent, failed, recovered orders, recovered revenue per currency, message spend and recovery rate; CSV. Documented attribution rules with last-touch so an order counts once.
- **Switch:** `SHOP_AUTOMATION_RESULTS_ENABLED`.

### v1.4-m: A/B test: hold back part of the audience and send the winner
- **Closes:** test on a sample, then send the best version.
- **Built:** Hold-out share (10 to 50%). Held recipients get status `held`. Job `broadcast.ab_decide` picks the winner by read, click or reply rate after H hours (ties go to A; too small a sample waits for a manual choice). Manual release route. Held recipients are re-checked for consent and send window on release.
- **Switch:** `CAMPAIGN_AB_TEST_ENABLED`.

### v1.5-a: Voice notes become text for the team
- **Closes:** written transcripts of voice notes and translation of them.
- **Built:** **Owns the one speech-to-text module, `src/lib/ai/transcribe/`** (OpenAI audio endpoint and Gemini inline audio adapters, a fake for tests; audio only, 16 MB, default 5 minutes). Table `message_transcripts` with the same visibility rule as messages. Job `ai.transcribe_audio`, queued by a new inbound stage with the row inserted "pending" first; idempotent.
- **Switch:** `VOICE_TRANSCRIPTS_ENABLED` plus the workspace switch.

### v1.5-c: Choose what happens when the AI does not know
- **Closes:** set what happens when the AI does not know.
- **Built:** Per agent: a hand-over message (up to 900 characters, empty = silent as today) and "hand the chat to" a chosen person, the queue, or the last person who handled this customer. Stored in the existing handoff rules JSON, **sharing V1 batch A's holding-message setting**. Sent once, before the pause, only on not-knowing hand-overs (not after a sensitive-topic block unless ticked). New `lastHandlerTx` helper.
- **Switch:** `AI_FALLBACK_MESSAGE_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
