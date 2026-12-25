# ca0-c: Test harness in `services/voice/bakeoff/`

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-0](WAVE.md) | **Size:** M | **Status:** Code written, not checked

## Goal

Test harness in `services/voice/bakeoff/`

## Design

- **What is built:** Test harness in `services/voice/bakeoff/`: replay audio through each STT; render each voice at 8 kHz and play it over a real call; LLM tool test with 6 tools; delay probes from a Mumbai machine
- **Areas:** New folder only
- **Migration:** No
- **Switch:** None

## Done, with proof

Code saved on `d/feat/voice-bakeoff-tools`, only on System D. Tests: not checked.

## Left

Compare the code with Design and run its tests. The owner decides whether it goes on GitHub.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
