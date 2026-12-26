# ca2-a: Captured fields and approval

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** L | **Status:** Code done, tested and pushed. Test calls not checked

## Goal

Captured fields and approval

## Design

- **Built:** `voice_call_summaries`, `voice_captured_fields`; queued job `voice.postcall` (transcript plus tool log to the LLM with a fixed output shape; each value must cite turn numbers and a quote that really appears in those turns, or it is dropped); write rules of section 3.5 using `fillEmptyContactField`; `city` added to the field writer; needs-review kind `voice_field`; audit entry and undo; held through the existing AI budget (`reserveAi`, `settleAi`).
- **Migration:** yes. **Switch:** `VOICE_CAPTURE_ENABLED`.
- **Tests:** empty field is written; different existing value becomes a proposal and the contact is unchanged; confidence 0.79 is not auto-written; a value whose quote is not in the transcript is dropped; job run twice writes once; undo restores; second workspace sees nothing.
- **Done when:** on 100 CA-0 test calls, auto-written fields are at least 95% correct.

## Done, with proof

Commit 15f975f7 on `d/feat/ai-calling-agent-ca2`, pushed 26 December 2026. Three second reviews, findings fixed.

| Check | Result |
|---|---|
| Unit tests | 23,178 passed |
| Database tests | 5,935 passed, 11 skipped; all calling, contacts, needs review and tenancy ones again on the final code: 720 passed |
| Typecheck, lint, production build | Passed. Lint and build ran after the last code change |
| Calling browser tests | 11 of 11 |

## Left

- 100 CA-0 test calls for "Done when": not checked, needs the accounts.
- Quality of a real AI model, native check of the translations, a real screen reader: not checked.

## Decisions

- 26 December 2026: automatic writing is a setting per agent and is off until the owner decides. Staff approve every field.
- 26 December 2026: a value counts as confirmed only when the agent asked for that value alone and the caller plainly said yes. When unsure, staff decide. Automatic writes will be rare; measure on the 100 test calls before loosening the rule.
- For ca2-c: the agent prompt must read back one value at a time.

- 26 December 2026: with custom staff roles, reading the values needs View on contacts; approving, rejecting, undoing and turning automatic writing on need Use on contacts.

## Next step

Run the 100 test calls when the accounts exist. Build goes on with [ca2-b](ca2-b.md).
