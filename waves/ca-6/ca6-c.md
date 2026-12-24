# ca6-c: Live hand-off

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-6](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

Live hand-off

## Design

- **What is built:** Live hand-off: staff join the same media room from the browser; AI leaves after a spoken hand-over; phone-to-phone transfer through Plivo for phone calls only
- **Areas:** `src/lib/calls/`, `src/components/voice/`
- **Migration:** Small
- **Switch:** `VOICE_TRANSFER_ENABLED`
- **Tests:** WhatsApp call cannot be sent to a phone number; hand-off keeps recording state and billing right

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
