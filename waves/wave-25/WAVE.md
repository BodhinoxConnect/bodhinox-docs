# Wave 25

**Status:** Finished and merged
**Pull request:** [#235](https://github.com/BodhinoxConnect/bodhinox_chat/pull/235), merged 2026-12-18 as `9c4ecaf7`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v2.4-e1 | Link-in-bio page: unlimited links and a sign-up form | M | Done | [#235](https://github.com/BodhinoxConnect/bodhinox_chat/pull/235) `9c4ecaf7` |
| v2.4-f | Web forms base, half-filled answers and finish reminder | M | Done | [#235](https://github.com/BodhinoxConnect/bodhinox_chat/pull/235) `9c4ecaf7` |
| v2.4-j | Hide a message from the team ("delete for me") | S | Done | [#235](https://github.com/BodhinoxConnect/bodhinox_chat/pull/235) `9c4ecaf7` |

## What was built

### v2.4-e1: Link-in-bio page: unlimited links and a sign-up form
- **Closes:** only 12 links; no email sign-up or contact form; only inside the store plan.
- **Built:** Extend the existing link page (`src/app/s/[handle]/links`): no fixed link limit (a sane server cap), an optional sign-up block (name, email, phone, consent) saving to contacts with source "link page". Plan gating goes through entitlements so the owner can make it free without code.
- **Switch:** `LINK_PAGE_V2_ENABLED`.

### v2.4-f: Web forms base, half-filled answers and finish reminder
- **Closes:** no web forms, so nothing keeps half-filled answers or sends a finish-your-form reminder.
- **Built:** Smallest web form: owner builds fields (reuse the WhatsApp forms field types where possible), public page by link, answers saved per step to a draft linked to the contact when known, and one reminder (DM or WhatsApp, within the rules of each channel) if not finished. V2.2 "web forms and pre-chat forms" and V3 "web forms sent from a DM" extend this base.
- **Switch:** `WEB_FORMS_ENABLED`.

### v2.4-j: Hide a message from the team ("delete for me")
- **Closes:** register INBOX-19.
- **Built:** Hide a message in the inbox for the team (admins can show hidden), audited. Meta allows no delete for the customer; say so in the UI.
- **Switch:** `HIDE_MESSAGE_ENABLED`.

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
