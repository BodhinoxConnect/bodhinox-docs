# ca5-d: API scopes and routes

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-5](WAVE.md) | **Size:** M | **Status:** Not started

## Goal

API scopes and routes

## Design

- **What is built:** API scopes and routes; `voice.*` webhooks; field sync to outside CRMs after staff approval
- **Areas:** `src/lib/api/v1/`, `webhooks/events.ts`, `integrations/crm/`
- **Migration:** Small
- **Switch:** `VOICE_API_ENABLED`
- **Tests:** Scope checks; webhook carries ids, not words; CRM push once

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
