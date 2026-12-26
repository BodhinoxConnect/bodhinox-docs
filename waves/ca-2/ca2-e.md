# ca2-e: Surfaces and housekeeping

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Designed against the code, building starts after ca2-d

## Goal

Surfaces and housekeeping

## Design

- **Built:** timeline merge; inbox call card; "From calls" panel and workspace approve list; events `voice.call.completed`, `voice.call.missed`, `voice.field.proposed` (ids and codes only); outside-CRM call log for phone calls; basic analytics; every voice table added to contact merge, contact erasure, workspace purge and the retention job.
- **Migration:** yes (merge function, new version). **Switch:** `VOICE_CAPTURE_ENABLED`.
- **Tests:** merge moves calls and fields; erasure removes turns, summaries, fields and recordings; retention deletes on the boundary day; one call gives one timeline entry.

## Done, with proof

Nothing yet.

## Left

Everything in Design.

## Decisions

- 26 December 2026: merge, erasure, purge and retention already cover every voice table, with database tests for most. No new merge version and no migration.
- Events are named `voice_call.completed`, `voice_call.missed` and `voice_field.proposed`, because the database allows one dot. Webhooks only, once per call or field, confirmed calls only, ids and codes only.
- Emergency alert to owners and admins after the call, with a neutral text and no name.
- Saving the fields, actions or words list is refused when someone else changed it meanwhile.
- "Delete chat" and "Clear messages" say that calls stay, only in workspaces with AI calls.
- Who sees a phone call without a chat stays as it is, owners and admins, until the owner decides.

## Next step

Three jobs after ca2-d is closed: end of a call; CRM log, webhooks and lists; settings and screens.
