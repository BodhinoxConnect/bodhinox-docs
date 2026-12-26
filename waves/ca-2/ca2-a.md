# ca2-a: Captured fields and approval

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** L | **Status:** Being built

## Goal

Captured fields and approval

## Design

- **Built:** `voice_call_summaries`, `voice_captured_fields`; queued job `voice.postcall` (transcript plus tool log to the LLM with a fixed output shape; each value must cite turn numbers and a quote that really appears in those turns, or it is dropped); write rules of section 3.5 using `fillEmptyContactField`; `city` added to the field writer; needs-review kind `voice_field`; audit entry and undo; held through the existing AI budget (`reserveAi`, `settleAi`).
- **Migration:** yes. **Switch:** `VOICE_CAPTURE_ENABLED`.
- **Tests:** empty field is written; different existing value becomes a proposal and the contact is unchanged; confidence 0.79 is not auto-written; a value whose quote is not in the transcript is dropped; job run twice writes once; undo restores; second workspace sees nothing.
- **Done when:** on 100 CA-0 test calls, auto-written fields are at least 95% correct.

## Done, with proof

Server part and screens: commits 560cdfc4, 849af710, ff3d8bfd and e3cd0206, not pushed yet. Two second reviews done, findings fixed. Calling browser tests: 11 of 11. First numbers: Database tests of the changed areas passed (voice, tenancy, privacy, contacts, needs review: 1,784 in the largest run; 21 in the new file). Full test runs, build and browser tests: not checked. Quality of a real AI model: not checked.

## Left

Put it on top of CA-1 9fc49423, fit it to custom staff roles (approving a value also needs the right to change contacts), full tests, push. Then 100 CA-0 test calls for "Done when".

## Decisions

- 26 December 2026: automatic writing is a setting per agent and is off until the owner decides. Staff approve every field.
- 26 December 2026: a value counts as confirmed only when the agent asked for that value alone and the caller plainly said yes. When unsure, staff decide. Automatic writes will be rare; measure on the 100 test calls before loosening the rule.
- For ca2-c: the agent prompt must read back one value at a time.

## Next step

Finish the update to CA-1 9fc49423, then full tests and push on `d/feat/ai-calling-agent-ca2`.
