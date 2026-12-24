# Wave 25 results (2026-12-18)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/235 (branch `feat/wave-25`, head e931eee6). Not merged.
Batches: v2.4-e1 (link page v2), v2.4-f (web forms), v2.4-j (hide message), plus one integration fix.

## v2.4-e1: link page with more links

- **Switch:** `LINK_PAGE_V2_ENABLED` (exactly `true` on Bodhinox-Web and Bodhinox-Worker; unset = off, behaviour unchanged).
- **Migrations:** `20270303100000_link_page_v2`, `20270303100020_link_page_plus_all_plans`, `20270303100100_link_page_v2_validate`.
- **Owner actions:**
  - Decide how to meet the 18 December decision ("link page free for everyone, no store plan needed"). NOT met yet: the page still needs a published shop and the `storefront` plan feature. Suggested follow-up batch (with v2.4-e2).
  - To switch on: set `LINK_PAGE_V2_ENABLED=true` on web and worker (restart is enough).
  - To make extra links paid later: turn `link_page_plus` off on chosen plans in Platform > Plans.
- **Limits:** no sign-up form (moved to e2 per master plan 10.1); links after the 12th are kept on save when the key or switch is off; lists over 60,000 bytes refused as 400; a 402 plan refusal shows the generic "invalid" toast.

## v2.4-f: web forms

- **Switch:** `WEB_FORMS_ENABLED` (web and worker, exactly `true`) plus build variable `NEXT_PUBLIC_WEB_FORMS_ENABLED` for the entry button; both off by default.
- **Migrations:** `20270303200000_web_forms`; plus `20270303200100_web_form_drafts_merge` added in the bundle.
- **Owner actions:**
  - Decide whether the "finish your form" reminder counts as marketing (today: "automated" consent level, like flows).
  - Decide whether finishing from a personal link may overwrite contact name, email, company and custom fields (forwarded links can do it).
  - Decide how long finished anonymous submissions are kept (today: for ever, up to 2,000 per form per day).
  - Before merging: check no shop has a redirect starting with `/f/` (with the switch off, `/f` and `/f/...` now return the plain 404 on custom shop domains).
  - Contact merge: now handled in the bundle (see below); no decision needed.
- **Limits:** `save_to` job uses the form's current definition when it runs; the reminder is tied to the conversation the link was sent in; no component test renders the page.

## v2.4-j: hide a message from the team

- **Switch:** `HIDE_MESSAGE_ENABLED` (web and worker, default off). Read filters apply whether on or off.
- **Migrations:** `20270303300000_message_hide`, `20270303300100_message_hide_validate`.
- **Owner actions:** set `HIDE_MESSAGE_ENABLED=true` on web and worker once wave 25 is live, when you want the Hide button.
- **Limits:** search and inbox list search skip hidden messages for everyone (owners open the thread); unhiding does not restore the list preview; not recalled from notifications already sent, compliance/workspace exports, v1 API, or worker paths (AI auto-reply, flows, webhooks).

## Integration fix in the bundle

- Merging two contacts that both had an open draft of the same web form failed (23505 on `web_form_drafts_open_contact_key`). Fixed with migration `20270303200100_web_form_drafts_merge` (keep-one trigger, like `crm_record_links`) and a new integration test.
- Cross-tenant route cases added for `web-forms/[id]` (GET, PATCH, DELETE), `web-forms/[id]/responses` (GET), `inbox/messages/[messageId]/hide` (POST, DELETE).
