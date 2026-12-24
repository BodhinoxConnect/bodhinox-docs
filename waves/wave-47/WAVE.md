# Wave 47

**Status:** Finished and merged
**Pull request:** [#266](https://github.com/BodhinoxConnect/bodhinox_chat/pull/266), merged 2026-12-23 as `9737caba`
**Live:** confirmed on web and worker (Railway)

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v3.0-f | Download or email chat history | M | Done | [#266](https://github.com/BodhinoxConnect/bodhinox_chat/pull/266) `9737caba` |
| v3.1-a | Personalise safely: fallback text, and a picture or file per person | M | Done | [#266](https://github.com/BodhinoxConnect/bodhinox_chat/pull/266) `9737caba` |
| v3.1-d | Tidy templates, Hindi library texts, one-tap login codes | M | Done | [#266](https://github.com/BodhinoxConnect/bodhinox_chat/pull/266) `9737caba` |

## What was built

### v3.0-f: Download or email chat history
- **Closes:** V3 "Download or email chat history".
- **Built:** The single-chat export (`src/app/api/conversations/[id]/export/route.ts`) gains a date range, the formats CSV, Excel (the v3.0-e writer) and plain text, an option to include media as a zip, and "email it to me". Large exports run as a queued job that writes to private storage and sends the signed-in member a link that expires in 24 hours and needs sign-in to open. Calls appear as lines with time and length.
- **Switch:** `CHAT_EXPORT_V2_ENABLED`.

### v3.1-a: Personalise safely: fallback text, and a picture or file per person
- **Closes:** V3 "Personalise each message".
- **Built:** (1) Each variable in the campaign wizard gets an optional fallback text. At build time `src/lib/broadcasts/create-campaign.ts` (about lines 286-288) fills an empty value with the fallback. With no fallback, the owner chooses once per campaign: "skip people with a missing value" (default) or "send with the value left empty". (2) A CSV column may hold a link to a picture or document per person for the template header.
- **Switch:** `CAMPAIGN_FALLBACK_VALUES_ENABLED`, `CAMPAIGN_MEDIA_PER_PERSON_ENABLED`.

### v3.1-d: Tidy templates, Hindi library texts, one-tap login codes
- **Closes:** V3 "Organise templates", "Ready-made template library" (Hindi), "One-time password templates" (one-tap only).
- **Built:** (1) `src/components/settings/template-manager.tsx`: multi-select with bulk archive and bulk delete (delete calls Meta once per template through a queued job; archive is ours only and hides the template from pickers). A template can be limited to chosen teams. (2) `src/lib/whatsapp/template-library.ts` gets Hindi wording for every library entry, checked by the Hindi reviewer.
- **Switch:** `TEMPLATE_ORGANISE_ENABLED`, `TEMPLATE_ONE_TAP_ENABLED`.

## Left after release

### What the owner must do or decide

1. **Hindi review:** have a native speaker read `src/lib/whatsapp/template-library-hi.json` before `TEMPLATE_ORGANISE_ENABLED`. If the stop button's wording changes, change `src/lib/contacts/consent.ts` too; a test fails if they differ.
2. **Chat export:** keep `HIDE_MESSAGE_ENABLED` and `WHATSAPP_CALLING_ENABLED` equal on web and worker. The email link needs `SMTP_URL`, `AUTH_EMAIL_FROM` and `APP_URL` on both. After turning it on, test one zip with an emailed link in an internal workspace: real S3 multipart upload and real SMTP were not tested.
3. **Campaigns:** turn the two switches on only when web and worker both show SUCCESS on this release; an older worker would send the template's sample header to everyone. First do the two checks in `docs/deployment/railway.md`, "Safer personalised campaigns".
4. **One-tap codes:** before the switch, create one one-tap template on a real WhatsApp Business account, run Sync from Meta and check it is still an authentication template with its apps.

### Known limits

- **v3.0-f:** an agent may have to export again after a message is hidden, although the file was clean. Deleting a contact or chat without erasure blocks the download at once, but the file stays until its 24 hours are over. The emailed link shows a plain 401 to someone not signed in. Expired and failed rows (ids and counts only) stay until the workspace is deleted. A chat with more than 5,000 calls in the range lists the newest 5,000 without saying so. If a file is missing in storage, the audit log still shows a download.
- **v3.1-a:** links that do not answer delay the whole campaign by about three minutes, longer when many time out (each gets four tries of up to 5 seconds, four links at a time); after that only those people are failed, and "Retry failed" can take them. A host that keeps answering 401 or 403 to our check stays refused, even if Meta could open the file. With the fallback switch on, a request without a choice (an old browser tab) skips people with a missing value. If a template's header type changes between scheduling and start, links are checked against the old type. The new wizard controls were not checked in a real browser.
- **v3.1-d:** an API campaign never ends, so it is listed before a delete but does not block it; settings that use a template, and paused or switched-off flows, automations and sequences, are also only listed; draft campaigns are not listed, because a draft sends nothing. Deleting the last team a template is limited to opens it to everyone; the question says how many. The delete at Meta was tested only with Meta faked. The checkout template picker shows blank when its saved template is archived, but keeps it. A chat asks for at most 100 different template names at a time. The browser suite now runs with `TEMPLATE_ORGANISE_ENABLED` on.

Full results: [wave-47-results.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/backlog/wave-47-results.md)
