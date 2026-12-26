# Wave 41

**Status:** v2.3-b in progress since 26 December 2026, branch `a/feat/sms-campaigns`. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v2.3-b](v2.3-b.md) | SMS in campaigns and flows, with opt-out | M | In progress | - |
| [v2.3-c](v2.3-c.md) | Login codes by SMS | S | Not started | - |

## Plan

- **Needs first:** Wave 40 merged. v2.3-c also after wave 50, because both change sign-in and access.
- **Side by side:** The two features can be built side by side. Not beside wave 42.
- **Workers:** guardian: sending, opt-out, login codes, migrations. Builder: wizard and flow step. Maker: texts. Tester: extra tests. See the feature pages.
- **Migration date:** 20270413; v2.3-b uses 10xxxx, v2.3-c uses 20xxxx. Check it against `main` again before the merge.
- **Owner supplies:** Promotional and login-code templates, the opt-out link domain on the DLT list, five test phones, Bodhinox's own SMS values on Railway.

**Files shared with other work:**

- Flow engine (`src/lib/flows/`): then waves 42, 44, 52, 53, in that order.
- `src/lib/channels/capabilities.ts`, `src/types/index.ts`, `src/lib/analytics/failures.ts`: then wave 43.
- `src/lib/broadcasts/create-campaign.ts`, `src/lib/commerce/event-rules.ts`: then wave 42.

## Decisions

26 December 2026, planning:

- Promotional SMS goes out 10:00 to 21:00 India time, from the TRAI schedule (older plan: 09:00).
- Opt-out is our own link plus the provider's result codes. No provider list to read was found.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

v2.3-b is being built on top of wave 40's branch. It is released after wave 40. One real SMS must arrive before any SMS switch goes on.
