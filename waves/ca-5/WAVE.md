# CA-5: Automation (AI Calling Agent)

**Status:** On System D. System D keeps this page current.

**Goal:** calls become one more step in the tools customers already use.

**Features:** (1) "AI call" flow step that waits for the outcome and branches; (2) automation trigger and action; (3) sequence step; (4) recipes; (5) public API and signed webhooks; (6) outside-CRM sync of fields.

**Done when:** each batch's tests pass and one real flow on the internal workspace has called, branched on the outcome and sent its WhatsApp follow-up exactly once. **Depends on:** CA-4; no flow-engine batch open elsewhere. **Owner needs:** one outside CRM test account. **Cut:** call steps inside Instagram flows.

## Features

| Feature | What it is | Size | Status |
|---|---|---|---|
| [ca5-a](ca5-a.md) | Flow node `ai_call` with a new capability | L | Not started |
| [ca5-b](ca5-b.md) | Trigger "AI call finished (outcome)" and action `start_call` | M | Not started |
| [ca5-c](ca5-c.md) | Sequence call step | M | Not started |
| [ca5-d](ca5-d.md) | API scopes and routes | M | Not started |

## Decisions

None yet.

## Next step

Start with the first feature that is not done.
