# ca6-b: AI on WhatsApp calls

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-6](WAVE.md) | **Size:** L | **Status:** Not started

## Goal

AI on WhatsApp calls

## Design

- **What is built:** AI on WhatsApp calls: the voice row links to `whatsapp_calls`; combined read hides the pair; existing permission rules reused; option in call hours "AI answers"; AI takes the call before ringing or after N seconds
- **Areas:** `src/lib/whatsapp/calling/*`, `src/lib/calls/*`, `src/lib/voice/`
- **Migration:** Yes
- **Switch:** `VOICE_WHATSAPP_AI_ENABLED`
- **Tests:** One history line, one CRM log; staff and AI cannot both accept; no call without permission; never a phone-network leg

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
