# AI Calling Agent

**Status:** On System D

An AI agent that answers and places phone calls for a business and fills the CRM. Order: CA-0 to CA-8, one after the other.

| Wave | What it is | Features |
|---|---|---|
| [CA-0](../waves/ca-0/WAVE.md) | Bake-off | 5 |
| [CA-1](../waves/ca-1/WAVE.md) | Call core | 5 |
| [CA-2](../waves/ca-2/WAVE.md) | CRM brain | 5 |
| [CA-3](../waves/ca-3/WAVE.md) | Lines, money, rules, and the first outside pilot | 6 |
| [CA-4](../waves/ca-4/WAVE.md) | Campaigns | 4 |
| [CA-5](../waves/ca-5/WAVE.md) | Automation | 4 |
| [CA-6](../waves/ca-6/WAVE.md) | WhatsApp calls by AI, and live hand-off | 4 |
| [CA-7](../waves/ca-7/WAVE.md) | Quality and scale | 7 |
| [CA-8](../waves/ca-8/WAVE.md) | Later (not designed yet) | - |

## Rules only for this work

- New code goes in new folders: `src/lib/voice/**`, `src/app/api/voice/**`, `src/app/api/internal/voice/**`, `src/app/(dashboard)/voice/**`, `src/components/voice/**`, `services/voice/**`.
- Every call and every action that reaches outside goes through `dispatchOnce` or a once-only key. Nothing is dialled twice blindly.
- Every feature is behind a switch that is off. `VOICE_DIALING_PAUSED=true` stops all outbound calls.
- No transcript, name, number or recording in any log.
- Migration stamps use a time part that starts with 9, so they do not clash with other waves.
- Costs and legal notes are not in this public repo. The owner has them.
