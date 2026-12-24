# Wave 20

**Status:** Finished and merged
**Pull request:** [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230), merged 2026-12-18 as `95b54a14`
**Live:** part of a later release that was confirmed live

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| v1.5-e | AI sends product photos and documents | M | Done | [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230) `95b54a14` |
| v2.1-e | Zoho CRM connection | M | Done | [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230) `95b54a14` |
| v2.1-f | Salesforce connection | M | Done | [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230) `95b54a14` |
| v2.1-g | LeadSquared connection | M | Done | [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230) `95b54a14` |
| v2.1-h | CRM details beside the chat | M | Done | [#230](https://github.com/BodhinoxConnect/bodhinox_chat/pull/230) `95b54a14` |

## What was built

### v1.5-e: AI sends product photos and documents
- **Closes:** AI sends product photos and documents.
- **Built:** Asset kinds `media` and `document` (media-library ids) and a product-photo action using a short per-reply id; the image URL stays on the server. Text goes as the caption when it fits; one attachment per reply. A file used by an agent cannot be deleted silently (`ai_agent` reference source).
- **Switch:** `AI_MEDIA_REPLIES_ENABLED`.

### v2.1-e: Zoho CRM connection
- **Closes:** CRM connections (Zoho).
- **Built:** Full adapter in its own folder. Multi data-centre OAuth: the accounts server and API domain returned by Zoho are checked against fixed host lists before any call. Search Leads then Contacts by phone, upsert, notes, calls, field list.
- **Switch:** `CRM_ZOHO_ENABLED`.

### v2.1-f: Salesforce connection
- **Closes:** CRM connections (Salesforce).
- **Built:** Full adapter in its own folder. Web-server OAuth with PKCE, production or sandbox. Phone search through parameterised search (no query strings built from input); Lead or Contact create and update; notes and calls as completed Tasks; converted leads handled; API-disabled editions give a clear error.
- **Switch:** `CRM_SALESFORCE_ENABLED`.

### v2.1-g: LeadSquared connection
- **Closes:** CRM connections (LeadSquared).
- **Built:** Full adapter in its own folder with key-based connect: the admin pastes host, access key and secret key; the keys are tested before saving. Lead capture, lookup by phone, custom activity for notes and calls (the customer supplies the activity code). A key form component.
- **Switch:** `CRM_LEADSQUARED_ENABLED`.

### v2.1-h: CRM details beside the chat
- **Closes:** CRM fields beside the chat.
- **Built:** A CRM section in the contact panel and contact page: the matched record's name, owner, stage, company, last activity and up to 8 admin-chosen fields, an "Open in …" link, Refresh, and "Create in CRM". Reads cached fields; refresh is a rate-limited job; auto-refresh when older than 15 minutes. Link rows are removed on contact erasure and disconnect.
- **Switch:** none of its own (needs a CRM switch and a connected workspace).

## Left after release

Switch-on steps, owner actions and known limits: [RESULTS.md](RESULTS.md)
