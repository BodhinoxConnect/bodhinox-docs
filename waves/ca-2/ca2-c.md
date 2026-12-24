# ca2-c: Context, memory and the spoken prompt

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

Context, memory and the spoken prompt

## Design

- **Built:** `src/lib/voice/prompt.ts` (spoken style: short sentences, one question, no lists, reply in the caller's language and mix, respect level, never claim to be human, tone rules by situation); session builder with customer facts, last call summaries and last chat summary, bounded in size and passed through `redactForProvider` and `delimitUntrusted`; knowledge digest preloaded at call start.
- **Migration:** no. **Switch:** `VOICE_AGENT_ENABLED`.
- **Tests:** prompt snapshot; redaction of card and ID numbers; text evals per language with scripted callers (wrong-language rate, reply length, "are you human" answered truthfully).

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
