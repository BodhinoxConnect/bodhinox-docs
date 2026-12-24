# Wave 18

**Status:** Finished and merged
**Pull request:** [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228), merged 2026-12-17 as `41a60dfe`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.4-g | No Bodhinox name on shop and order pages | S | Done | [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228) `41a60dfe` |
| v1.4-n | Public status page with outage subscriptions | M | Done | [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228) `41a60dfe` |
| v1.5-b | The AI and keyword rules understand voice notes | M | Done | [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228) `41a60dfe` |
| v1.5-k | AI automation doctor | M | Done | [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228) `41a60dfe` |
| v2.0-e2 | Call transcripts | M | Done | [#228](https://github.com/BodhinoxConnect/bodhinox_chat/pull/228) `41a60dfe` |

## What was built

### v1.4-g: No Bodhinox name on shop and order pages
- **Closes:** no Bodhinox name on order pages.
- **Built:** Setting "Remove Bodhinox branding" routed through one `shopBranding()` helper for shop pages, checkout, tracking, buyer emails and commerce PDFs. Plan-gated.
- **Switch:** `SHOP_WHITE_LABEL_ENABLED`.

### v1.4-n: Public status page with outage subscriptions
- **Closes:** status page for outages.
- **Built:** Public `/status` with component states and a 90-day history; staff post incidents from the platform console; email subscription with double opt-in and one-click unsubscribe; automatic "degraded" hint from existing health checks; a dashboard banner during an incident. `STATUS_PAGE_URL` can point to an outside page instead.
- **Switch:** `STATUS_PAGE_ENABLED`.

### v1.5-b: The AI and keyword rules understand voice notes
- **Closes:** AI understands customer voice notes; keyword rules on audio.
- **Built:** For audio that no flow or automation consumed, the transcription job carries a follow-up: under new stage checkpoints it runs keyword automations and flow keyword triggers on the transcript, then the AI reply if nothing matched. Context renders audio as "[Voice note] transcript". Empty or very short transcripts are left for a person (`voice_unreadable`). Per-agent switch "Answer voice notes".
- **Switch:** `AI_VOICE_REPLIES_ENABLED` plus the per-agent switch.

### v1.5-k: AI automation doctor
- **Closes:** AI finds broken or badly working automations.
- **Built:** Automation > Health and a "Why is this failing?" button. Fixed read-only signals (failed and stuck runs by step, drop-off per step, publish checks, keyword clashes, paused templates, disconnected numbers, AI skip reasons) feed deterministic findings with a severity and a fix key, useful with AI off. One AI task turns the top findings into plain explanations, validated to reference only the findings it was given.
- **Switch:** `AI_AUTOMATION_DOCTOR_ENABLED`.

### v2.0-e2: Call transcripts
- **Closes:** call transcripts.
- **Built:** Table `whatsapp_call_transcripts` and workspace setting `transcripts_enabled`. Job `whatsapp.call_transcribe`, queued when a recording becomes ready, sends the audio through the shared `src/lib/ai/transcribe/` module from v1.5-a, records usage and respects the AI budget. Shown as collapsible text under the call line, with Retry on failure. Adds webhook event `call.transcript_ready`.
- **Switch:** `WHATSAPP_CALL_RECORDING_ENABLED` plus `AI_ENABLED` and the workspace setting.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
