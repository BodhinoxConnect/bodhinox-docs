# ca4-d: Promotional mode

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-4](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Promotional mode

## Design

- **What is built:** Promotional mode: 140 line type, DLT sender record, consent proof per recipient, DND scrub hook, 10:00 to 21:00
- **Areas:** `src/lib/voice/compliance/`
- **Migration:** Yes
- **Switch:** `VOICE_PROMO_CALLS_ENABLED`, stays off
- **Tests:** Promotional content refused on a fixed-line number; no consent, no call

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
