# Wave 29

**Status:** Finished and merged
**Pull request:** [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247), merged 2026-12-22 as `0b93e4ff`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| fix-a | Consent and send checks in automations | M | Done | [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247) `0b93e4ff` |
| fix-b | Public web forms and website-chat AI job keys | S | Done | [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247) `0b93e4ff` |
| fix-c | No repeated alert emails, and sign-in cookies kept on return pages | S | Done | [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247) `0b93e4ff` |
| fix-d | Hourly cap on Instagram auto-hide, and auto-hide on live comments | S | Done | [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247) `0b93e4ff` |
| fix-e | Fast redirects on dashboard pages | S | Done | [#247](https://github.com/BodhinoxConnect/bodhinox_chat/pull/247) `0b93e4ff` |

## What was built

### fix-a: Consent and send checks in automations
- **Closes:** check 2, section C: store-event automations may send marketing templates without an opt-out check; "Record consent" is not flagged at publish; templates with named placeholders are not seen as needing values;
- **Built:** First prove each item with a failing test; drop any that the code already handles. (1) Every marketing-category template sent from `src/lib/commerce/event-rules.ts` and `src/lib/automations/meta-send.ts` goes through the same contact-level consent check the reorder reminder uses (`src/lib/commerce/order-followup.ts`, about line 313): the contact's newest answer wins, not the order's.
- **Switch:** none (safety fixes).

### fix-b: Public web forms and website-chat AI job keys
- **Closes:** section C: a personal web form link can overwrite contact details; no burst limit on `/f/`; finished anonymous answers kept for ever; website-chat AI job keys use an id chosen by the visitor's browser.
- **Built:** (1) A signed form link (`src/lib/web-forms/ref.ts`) may fill empty contact fields only; a changed name, phone or email is saved on the answer and shown to staff as "customer typed a different value". (2) Burst limit on `GET/POST /f/<key>` with `src/lib/rate-limit.ts`, per address and per form.
- **Switch:** none.

### fix-c: No repeated alert emails, and sign-in cookies kept on return pages
- **Closes:** section C: a dropped connection can send digest, urgent and new-device emails twice; an urgent alert held by quiet hours is still emailed after the person turns it off; Zoom and Google Sheets return pages clear the sign-in cookie;
- **Built:** (1) In `src/lib/notifications/digest.ts` (line 47) and `src/lib/auth/device-trust.ts` (line 291) a connection error after the message body was handed to the mail server counts as "unclear": the row is marked sent-unclear and is not tried again. Only errors before the hand-over are retried. (2) The instant-email job re-reads the member's preference just before sending.
- **Switch:** none.

### fix-d: Hourly cap on Instagram auto-hide, and auto-hide on live comments
- **Closes:** section C and Instagram pack cuts: auto-hide has no hourly limit; live-video comments are not auto-hidden.
- **Built:** `src/lib/instagram/comment-auto-hide.ts` takes a slot from the same hourly counter pattern as `src/lib/instagram/owner-limits.ts`, default 200 hides an hour per account, owner-editable. Over the cap the comment is left visible and marked "not hidden: hourly limit" in the moderation panel. Live comments use the same rules only if the comment webhook marks them;
- **Switch:** none for the cap (it only reduces actions); live comments behind the existing auto-hide switch.

### fix-e: Fast redirects on dashboard pages
- **Closes:** section C: `/inbox`, `/instagram/automations`, `/instagram/basics` (and `/whatsapp/automations`) redirect only after the whole app loads.
- **Built:** Move these redirects into `src/proxy.ts`, the way commit 32c1597c did for `/automation?kind=`. One table of old path to new path, matched before the page renders. No redirect may depend on data that needs a database read; those stay in the page.
- **Switch:** none.
