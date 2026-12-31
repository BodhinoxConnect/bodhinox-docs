# Wave 44

**Status:** v2.3-g is live since 31 December 2026. v2.3-h (RCS) stays on hold. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v2.3-g](v2.3-g.md) | Messenger in flows, automations and the AI | M | Live, 31 December 2026 | [371](https://github.com/BodhinoxConnect/bodhinox_chat/pull/371), main 2510a60df, live 15:32 |
| [v2.3-h](v2.3-h.md) | RCS sending through the SMS provider | M | Not started, on hold | - |

## Plan

- **Needs first:** v2.3-g: waves 42 and 43 merged. v2.3-h: ON HOLD until a provider with RCS is signed and one brand is verified.
- **Side by side:** Not beside waves 42, 43 or 52 (same files). v3.4-b from wave 53 can be built beside it.
- **Workers:** guardian: migrations, flow sending, AI replies; a second guardian reviews. Builder: support table and screens. Maker: texts. Tester: simple tests.
- **Migration date:** 20270416; v2.3-g uses 10xxxx. v2.3-h has 20xxxx, but takes a new date if it is built later. Check it against `main` again before the merge.
- **Owner supplies:** The Meta approval from wave 43. For RCS: a signed provider and a verified brand.

**Files shared with other work:**

- Flow engine: after wave 42, before wave 52.
- `src/lib/ai/auto-reply.ts`: then wave 56 (v3.4-d).
- `src/lib/whatsapp/inbound-actions.ts`: after wave 43, then waves 56 and 57.

## Decisions

26 December 2026, planning:

- This wave ships and counts as finished without v2.3-h.
- "Automations" on Messenger means flows. Payment, shop and booking steps are left out.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

v2.3-g is being built on top of pull request 362 (branches `a/feat/messenger-automation` and `a/feat/messenger-flows`), merged by the owner after it. Leave v2.3-h alone.
