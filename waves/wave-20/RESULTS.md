# Wave 20 results (2026-12-18)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/230 (branch feat/wave-20). Batches: v1.5-e, v2.1-e, v2.1-f, v2.1-g, v2.1-h. Not merged.

## v1.5-e: AI sends files and product photos
- **Switch:** `AI_MEDIA_REPLIES_ENABLED` (web and worker), off by default. It needs `AI_RICH_REPLIES_ENABLED` and the agent's own rich-replies switch. With it off, nothing changes.
- **Migrations:** 20270226100000_ai_agent_files, 20270226100010, 20270226100020, 20270226100100.
- **Owner actions:**
  - Before turning it on: open an agent, open Add a file and press Escape. The picker should close and the editor should stay open. Not checked in a browser.
  - Only JPG or PNG files uploaded to the workspace are sent. Pictures added only as web addresses, or only as WebP, are not.
- **Limits:**
  - Product pictures saved only as a web address are never sent.
  - An answer over 1,024 characters goes as text alone, without the file.
  - The hand-off for a file that cannot be sent reuses reason guard_blocked.
  - The editor can show more than 10 rows after files were kept while the switch was off. Saving is refused until some are removed.

## v2.1-e: Zoho CRM
- **Switch:** `CRM_ZOHO_ENABLED`, plus `CRM_ZOHO_CLIENT_ID` and `CRM_ZOHO_CLIENT_SECRET` (`CRM_ZOHO_REDIRECT_URI` is optional), on web and worker. Off by default. No migration.
- **Owner actions:**
  - Create the Zoho Server-based app (Multi-DC, the same secret for every data centre) and set the variables on both services.
  - Run the live checks in docs/deployment/railway.md on an India test organisation: (9) a lead waiting for approval, (10) a number only in a custom phone field, (11) a lead whose phone fields are hidden, (3) an organisation without Secondary_Email. If (2), (9) or (10) fails, keep the switch off.
- **Limits:**
  - With the switch off, connect answers 503, not 404.
  - Only the first 48 phone fields are read.
  - The fallback path costs extra API credits.
  - Mapped values over 255 characters are cut.
  - An unanswered call is sent as 00:01.
  - `approved=both` and the custom-field behaviour are untested against live Zoho.
  - Wave 20 integration: a number stored without its country code is now only a "possible" match. Nobody is linked or added, and the log says possible_match.

## v2.1-f: Salesforce
- **Switch:** `CRM_SALESFORCE_ENABLED` (web and worker), off by default. No migration.
- **Owner actions:** run the live checks in docs/deployment/railway.md first. Check (4) includes a hyphenated address such as anne-marie@my-shop.example.
- **Limits:**
  - Mapped values are not cut to the field length. A value that is too long makes Salesforce refuse the person.
  - ActivityDate is the UTC day.
  - Only text-type fields can be mapped.
  - The search keeps both objects before narrowing (a deliberate change from the plan).
  - The other-org warning shows whenever a connection exists. The dialog was not seen in a browser.
  - Wave 20 integration: the same "possible" rule as Zoho.

## v2.1-g: LeadSquared
- **Switch:** `CRM_LEADSQUARED_ENABLED` (web and worker), off by default. No migration and no new variable.
- **Owner actions:** none now. Switch it on only after a test against a real LeadSquared account.
- **Limits:**
  - At connect, 403 becomes no_permission and any other 4xx becomes unexpected_answer (HTTP 502).
  - The CRM log costs one extra worker read per page for record links.
  - The record URL, the Singapore web host, the phone format, activity time as UTC and MXDuplicateEntryException are still UNCONFIRMED.
  - Wave 20 integration: the same "possible" rule as Zoho.

## v2.1-h: CRM details beside the chat
- **Switch:** none of its own. It follows the CRM switches (anyCrmAvailable). With every CRM switch off: no panel, an empty list, refresh and add answer 404, nothing is queued, and exports are unchanged.
- **Migration:** 20270226500000_crm_record_panel_access (`GRANT UPDATE (display_fields)` and the policy member_push_status). In wave 20 its CREATE POLICY gained an additive-exception note for the migration lint, and its checksum was rewritten.
- **Owner actions:**
  - Confirm that viewers may see contact_push status, including the CRM external_id.
  - Confirm that an admin's Try again may send a contact while "Send new contacts" is off.
- **Limits:**
  - crm_record_links is left out of exports when the workspace has no links.
  - The automatic refresh counts only against each member's own limit of 30 a minute.
  - Every Try again on a contact send runs as manual.
