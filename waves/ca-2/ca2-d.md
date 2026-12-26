# ca2-d: Language packs and words

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Designed against the code, voice service part being built

## Goal

Language packs and words

## Design

- **Built:** in the service, per pilot language: readers for numbers, money, dates, times, phone numbers; honorific and name rules; yes/no word sets; filler and backchannel clips in each listed voice; read-back routine. In the app: `voice_pronunciations`, `voice_key_terms`, the Words screen; safety word lists for Hindi and Telugu scripts in `src/lib/voice/safety/` (the existing lists cover only Latin and Korean).
- **Migration:** yes. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** table tests of 200 numbers, dates and amounts per language checked by a native reader; sensitive-topic detection on Hindi and Telugu samples.

## Done, with proof

- Voice service: names spoken as the workspace spells them, codes digit by digit, writing rules per language, health and emergency rule. 959 tests, ruff and mypy pass at 5f2e7eb0e; review findings closed.
- App: word list with its settings block and two migrations, safety word lists for calls, more ways to say yes and no. Related tests and typecheck pass at 337808fb0.

- Second round of corrections: aa4ea57e9 and b5d7eb9b5. 1,827 related unit tests, 146 database tests and the typecheck pass.

## Left

Closing the review of the app part, then full tests, build, browser tests, push. Not checked: real sound, native readers, how the real model follows the rules.

## Decisions

- 26 December 2026: no own readers for numbers, money, dates and times: the voice reads them itself. A native listener hears 200 per language, and a reader is built only for a kind that fails. One small reader for long codes, digit by digit.
- No filler sounds until real calls show silence.
- One list of at most 30 words in the voice settings instead of two tables, shown in Settings > AI phone calls.
- The new safety word lists are for voice only, so live chats do not change.
- New spoken rule: no medical advice; in an emergency, say to call 112. The owner confirms the sentence.
- A summary is remembered for later calls only when the reading model says there was no danger in the call, and the word list agrees. One additive column, `remember`.
- Before automatic writing of fields is offered to anybody, the "agreed" check needs another round: a new value that only the agent names, and corrections without a no. Until then staff approve every field.
- Every Hindi and Telugu list is marked "not checked yet" until a native reader has read it.

## Next step

Close the review of the app part on `d/feat/ai-calling-agent-ca2-d`, bring in `d/fix/hide-indian-digits`, full tests, then into the CA-2 branch.
