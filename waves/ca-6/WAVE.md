# CA-6: WhatsApp calls by AI, and live hand-off (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** the AI also answers WhatsApp calls, and any AI call can be handed to a person while it is live.

**Features:** (1) AI answers WhatsApp calls always, after hours, or when nobody picks up; (2) AI places WhatsApp calls with permission; (3) live hand-off to staff in the browser with the summary on screen; (4) transfer of a phone call to a staff phone; (5) live calls panel.

**Done when:** ca6-a has a written pass; then each batch's tests pass and a WhatsApp call answered by the AI and handed to a staff member shows as one call everywhere. **Depends on:** #250 and #251 in `main`; the owner's real Meta test calls done; CA-3. **Owner needs:** a WhatsApp test number with calling enabled. **To confirm:** whether a number in Meta's SIP mode can still be answered by staff in the browser the old way (the research says SIP turns the Graph calling routes off for that number), Meta's rule on our own recording, Meta's official price. **Cut:** supervisor whisper and barge-in.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca6-a](ca6-a.md) | Proof on a test number | M | Not started |
| [ca6-b](ca6-b.md) | AI on WhatsApp calls | L | Not started |
| [ca6-c](ca6-c.md) | Live hand-off | L | Not started |
| [ca6-d](ca6-d.md) | Live calls panel and "take over" | M | Not started |

## Decisions

None yet.

## Next step

Start with the first feature that is not done.
