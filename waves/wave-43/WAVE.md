# Wave 43

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v2.3-f](v2.3-f.md) | Facebook Messenger in the inbox | L | Live, 31 December 2026 | [360](https://github.com/BodhinoxConnect/bodhinox_chat/pull/360), [362](https://github.com/BodhinoxConnect/bodhinox_chat/pull/362), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** Waves 50 and 51 (chat access rules) and 41 (channel list) merged. Merge pull request 287 first.
- **Side by side:** Build beside wave 42. Piece A (one shared Page subscription) is its own pull request and can go earlier than everything else here.
- **Workers:** guardian for pieces A to E, a second guardian reviews. Builder: screens. Maker: texts. Tester: simple tests.
- **Migration date:** 20270415, ten files. Check it against `main` again before the merge.
- **Owner supplies:** Meta App Review for Page messaging with business verification, a test Page with Instagram and a lead form, a test user. Start this early: Meta decides how long it takes.

**Files shared with other work:**

- `src/lib/instagram/unified-login.ts`, `connection.ts`: then wave 52 (v3.3-c), then wave 54.
- `src/lib/whatsapp/inbound-actions.ts`: then waves 44, 56, 57.
- `src/lib/inbox/` (routing, lifecycle): then wave 55 (v3.4-a).
- `src/lib/privacy/contact-erasure.ts`: also waves 51, 56, 57.
- Inbox list and contact panel: pull request 287.

## Decisions

26 December 2026, planning:

- Messenger is a chat channel like website chat, with its own table and login. It gets no menu section.
- Do not add message fields to the Page webhook in the Meta app before this wave is live.
- Tell System C about the new channel value before the switch is turned on.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Pieces A and B are being built (see the feature page).
