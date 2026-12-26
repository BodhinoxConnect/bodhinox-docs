# ca2-e: Surfaces and housekeeping

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** M | **Status:** Being built on `d/feat/ai-calling-agent-ca2-e`, on this laptop only

## Goal

Surfaces and housekeeping

## Design

- **Built:** timeline merge; inbox call card; "From calls" panel and workspace approve list; events `voice.call.completed`, `voice.call.missed`, `voice.field.proposed` (ids and codes only); outside-CRM call log for phone calls; basic analytics; every voice table added to contact merge, contact erasure, workspace purge and the retention job.
- **Migration:** yes (merge function, new version). **Switch:** `VOICE_CAPTURE_ENABLED`.
- **Tests:** merge moves calls and fields; erasure removes turns, summaries, fields and recordings; retention deletes on the boundary day; one call gives one timeline entry.

## Done, with proof

- Screens, texts in 17 languages and docs (d6d865e49, 9136bbf80, 4a98e9e52, b31d9097c, 37b329cff). 676 related unit tests and the typecheck pass.
- End of a call: events, CRM job, staff alert (32877065f), and their removal with the customer or the call (e54d37d31). 313 database tests in 16 files, 140 unit tests and the typecheck pass.
- Version check of the three lists and the contact filter of the approve list (a163cb3f3). 128 database tests in five files, 67 route tests and the typecheck pass.
- Webhook events and samples (fd1f0f4a1), AI calls in the outside-CRM log (e73a3782e), calls of one chat and the 30-day statistics (8e98570f2), contact timeline (676fef4aa). 140 database tests in nine files, 2,771 related unit tests and the typecheck pass.

## Left

Both second reviews found no leak; their findings are fixed (dab7661f7, bc5eaa5aa) and rechecked. Full tests (running at dab7661f7), browser tests, push. Not checked: a real call, native readers of the new texts.

## Decisions

- 26 December 2026: merge, erasure, purge and retention already cover every voice table, with database tests for most. No new merge version and no migration.
- Events are named `voice_call.completed`, `voice_call.missed` and `voice_field.proposed`, because the database allows one dot. Webhooks only, once per call or field, confirmed calls only, ids and codes only.
- Emergency alert to owners and admins after the call, with a neutral text and no name.
- Saving the fields, actions or words list is refused when someone else changed it meanwhile.
- "Delete chat" and "Clear messages" say that calls stay, only in workspaces with AI calls.
- Who sees a phone call without a chat stays as it is, owners and admins, until the owner decides.

## Next step

Full tests, browser tests, then into the CA-2 branch and push.
