# ca2-e: Surfaces and housekeeping

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Not started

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

None yet.

## Next step

Read Design, check it against the code on a fresh `main`, then start the branch.
