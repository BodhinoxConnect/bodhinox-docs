# Wave 21 results (2026-12-18)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/231 (branch feat/wave-21, not merged)

## v1.5-f: AI agent selling
- Switch: `AI_SELLING_ENABLED` (default off; needs `AI_RICH_REPLIES_ENABLED`) plus each agent's `ai_agents.selling` (default off).
- Migration: `20270227100000_ai_agent_selling` (additive column).
- Owner actions:
  - Switch-on order: `AI_RICH_REPLIES_ENABLED` on and tested, deploy web and worker, then `AI_SELLING_ENABLED=true` on worker, then web, then the agent's selling switch in an internal workspace.
- Limits:
  - Fallback from cart link to product links still sends the model's own words, which may mention a cart.
  - Worker crash after Meta accepts a cart link but before activation: older shop links stay live, no reminder queued.
  - A cart session refused by Meta stays unused until it expires.
  - Playground never offers shop items, cards or a cart link.

## v2.1-i: CRM chat notes
- Switch: `CRM_CHAT_LOG_ENABLED` (exactly "true", web and worker; off). Per connection `log_chats` and `log_ai_summaries`, both off.
- Migration: `20270227200000_crm_chat_log` (grant, function, AFTER UPDATE trigger; no new table).
- Owner actions:
  - Privacy policy, terms and DPA: message text goes to the connected CRM when an admin turns this on.
  - Privacy policy, DPA and erasure support answer: erasing a contact does not remove notes already in the CRM.
  - Confirm opted-out contacts get no chat notes (built that way, code `opted_out`).
  - Run the live checks per CRM in docs/deployment/railway.md, including 12,000-character notes on Zoho and LeadSquared.
  - Update the master plan's v2.1-i section (it uses one migration with a trigger).
- Limits:
  - Second-note guard relies on `crm_sync_log`, kept 90 days.
  - "Try again" fix has no database test of its own.
  - If a later note was cut at 200 messages or 12,000 characters, some lines of an earlier failed range may never reach the CRM.
  - Needs review shows no contact name for chat_log and ai_summary items.

## v2.1-k: Use WhatsApp from the CRM
- Switch: none new. Chat link off per connection until an admin picks a field; `/inbox/open` always on behind sign-in.
- Migration: `20270227300000_crm_chat_link_field` (additive grant).
- Owner actions:
  - Zoho: admin presses "Sign in to allow the chat link" in Choose fields.
  - Set `APP_URL` to the public origin on web and worker.
- Limits:
  - No backfill for already-linked contacts; a re-linked contact is not written again.
  - New message matches a whole number only against existing contacts.
  - A chat-link field gone from the CRM is only labelled missing.
  - Not tested on live Zoho: unticking UPDATE scopes on consent.
  - Two admins saving at the same instant has no database test.
  - `/inbox/open` is always on, not behind a switch.
