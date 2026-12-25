# CA-4: Campaigns (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** a business calls a list with AI, at a safe pace, inside calling hours, with retries and clear results.

**Features:** (1) campaign from a segment or a file with variables; (2) pacing by free lines; (3) window and holidays; (4) retry ladder by outcome; (5) pause, resume, edit; (6) estimate and cap; (7) results and export; (8) segment by outcome; (9) WhatsApp follow-up by outcome; (10) promotional mode, locked.

**Done when:** each batch's tests pass and a 500-contact campaign on the internal workspace finishes inside its window, under its cap, with no contact dialled more often than the ladder allows. **Depends on:** pilot gate passed. **Owner needs:** legal answer on promotional calls and how DND scrubbing is done in practice **(unverified)**. **Cut:** predictive dialling, time-zone logic outside India.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca4-a](ca4-a.md) | `voice_campaigns` | L | Not started |
| [ca4-b](ca4-b.md) | Campaign screens | M | Not started |
| [ca4-c](ca4-c.md) | Audience condition "last AI call outcome" | M | Not started |
| [ca4-d](ca4-d.md) | Promotional mode | M | Not started |

## Decisions

None yet.

## Next step

Start with the first feature that is not done.
