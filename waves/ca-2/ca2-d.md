# ca2-d: Language packs and words

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Language packs and words

## Design

- **Built:** in the service, per pilot language: readers for numbers, money, dates, times, phone numbers; honorific and name rules; yes/no word sets; filler and backchannel clips in each listed voice; read-back routine. In the app: `voice_pronunciations`, `voice_key_terms`, the Words screen; safety word lists for Hindi and Telugu scripts in `src/lib/voice/safety/` (the existing lists cover only Latin and Korean).
- **Migration:** yes. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** table tests of 200 numbers, dates and amounts per language checked by a native reader; sensitive-topic detection on Hindi and Telugu samples.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
