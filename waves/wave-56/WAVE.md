# Wave 56

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.4-c](v3.4-c.md) | Automatic translation of chats | M | Live, 31 December 2026 | [381](https://github.com/BodhinoxConnect/bodhinox_chat/pull/381), main 2510a60df, live 15:32 |
| [v3.4-d](v3.4-d.md) | The AI reads the outside CRM and moves deals in our pipeline | M | Live, 31 December 2026 | [381](https://github.com/BodhinoxConnect/bodhinox_chat/pull/381), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.4-c after wave 43 (`inbound-actions.ts`). v3.4-d after wave 44 (`auto-reply.ts`). fix-l is done.
- **Side by side:** Both features side by side (v3.4-c no longer changes `auto-reply.ts`), and beside wave 55.
- **Workers:** guardian: budget stop, delete and erase paths, CRM data in replies, migrations. Builder: jobs, routes, deal moves. Maker: screens and texts. Tester: tests.
- **Migration date:** 20270421; v3.4-c uses 20xxxx, v3.4-d uses 30xxxx. Check it against `main` again before the merge.
- **Owner supplies:** The credit price for one automatic translation. A CRM test account.

**Files shared with other work:**

- `src/lib/whatsapp/inbound-actions.ts`, `message-revoke.ts`, `src/lib/privacy/contact-erasure.ts`: then wave 57.
- `src/lib/ai/auto-reply.ts`: only v3.4-d, after wave 44.
- CRM `connection.ts`, `providers.ts`, CRM card: then wave 57.
- AI features panel: v3.4-a (wave 55) first.

## Decisions

26 December 2026, planning:

- Translation stops before AI replies do: at 80% of the plan's own credits, or at a daily limit.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. After waves 43 and 44 are merged: start both features.
