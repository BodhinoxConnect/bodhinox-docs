# ca2-c: Context, memory and the spoken prompt

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Designed against the code, building starts after ca2-b is pushed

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

- 26 December 2026: the prompt stays in the Python voice service (`services/voice/voice_service/prompt.py`), because the voice, the opener and the action notes exist only there. No `src/lib/voice/prompt.ts`. The app sends data; the service owns rules and fences.
- The knowledge digest exists since CA-1. Missing and to build: short summaries of the newest 2 earlier AI calls, the fields to ask for, one question per turn, tone rules, and a read-back that the check of ca2-a accepts.
- Memory goes only to a call whose caller is proven and whose agent may look up customer facts. Today that is no live call; it starts with WhatsApp calls (CA-6).
- Never in memory: staff notes, staff chat summaries, phone, address, payment data. The last chat is not included; decide with CA-6.
- `session` gets two optional fields, `memory` and `capture_goals`. No migration. Either side can be deployed first.

## Next step

Two jobs on `d/feat/ai-calling-agent-ca2`: the app side, then the voice service. Then review, full tests, push.

Also in this feature: three small hand-off corrections from the ca2-b review (workspaces without tasks). Details are in the build design on this laptop.
