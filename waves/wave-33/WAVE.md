# Wave 33

**Status:** Finished and merged
**Pull request:** [#252](https://github.com/BodhinoxConnect/bodhinox_chat/pull/252), merged 2026-12-22 as `b8352594`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| left-e | Flows and automations on website chat | L | Done | [#252](https://github.com/BodhinoxConnect/bodhinox_chat/pull/252) `b8352594` |

## What was built

### left-e: Flows and automations on website chat
- **Closes:** V1.2 cut: on website chat only the AI answers.
- **Built:** Website chat becomes a flow channel. `src/lib/channels/capabilities.ts` gains a support table for `webchat` (text, buttons as quick replies, media, collect input, AI step, conditions, tags, assign, hand-off; no templates, forms or catalogue). Flow scope gains `webchat`; publish validation refuses unsupported steps. Sends go through `src/lib/ai/webchat-send.ts` wrapped in outbound intents.
- **Switch:** `WEBCHAT_FLOWS_ENABLED`.
