# Wave 19 results (2026-12-18)

Branch `feat/wave-19`. Taken from the pull request text.

## v1.5-d: AI replies with buttons and ready-made messages

**Why:** the AI could only answer in plain text, even when a few buttons or a message the team already wrote would be clearer.

**What changes**
- On WhatsApp the AI can answer with up to 3 buttons or a list, or send one saved message or approved template from a list an admin chose for that agent. On Instagram it can add up to 3 buttons.
- A tap on an AI button goes back to the AI as if the customer had typed it. The test chat previews what would be sent.
- Each customer message gets one AI message. If Meta's answer is unclear, nothing is sent again and the chat appears in Needs review.
- Contacts who opted out get no AI-sent templates. This is checked again just before sending.

**Switch and behaviour with it off:** `AI_RICH_REPLIES_ENABLED` on web and worker, plus each agent's own "Buttons and ready-made messages" switch; both are off by default. With it off, every AI reply is plain text, the agent's settings for this are hidden, and a tap on an earlier AI button waits for a person.

**Owner actions**
- Before customers get this, confirm that the editor's note on template cost matches Meta's current pricing page. Nobody has confirmed it yet.
- To switch on: set `AI_RICH_REPLIES_ENABLED=true` on Bodhinox-Worker first, then on Bodhinox-Web. Then turn the agent switch on for one agent in an internal workspace and try it.

**Limits**
- The AI cannot send templates that need values or have a WhatsApp form button.
- If a contact's opt-out cannot be read, it counts as opted out.
- The allowed-messages list's save queue is unit-tested, but its clicks and focus were not tested in a browser.

## v2.1-d: CRM connections, HubSpot first

**Why:** teams that use HubSpot had to copy new contacts over by hand.

**What changes**
- An admin can connect one HubSpot account per workspace in Settings > Integrations.
- Each new contact with a phone number is looked up in HubSpot by phone, then by email. Someone already there is linked and never changed; otherwise one contact is created.
- A log shows what was sent, with Try again. Unclear creates wait under Needs review and are never re-sent on their own.
- Admins are alerted once when HubSpot withdraws the sign-in.
- A connected CRM counts toward the plan's integrations limit.

**Switch and behaviour with it off:** `CRM_HUBSPOT_ENABLED` (exactly `true` on web and worker), with `CRM_HUBSPOT_CLIENT_ID` and `CRM_HUBSPOT_CLIENT_SECRET`; off by default. With it off, HubSpot cannot be connected and the sign-in callback answers 404. The migration adds a trigger on new contacts, which queues nothing for a workspace without a connected CRM. `CRM_ZOHO_ENABLED`, `CRM_SALESFORCE_ENABLED` and `CRM_LEADSQUARED_ENABLED` are listed but do nothing yet.

**Owner actions**
- Create a HubSpot public OAuth app with redirect URL `<APP_URL>/api/integrations/crm/hubspot/callback` and scopes `crm.objects.contacts.read`, `crm.objects.contacts.write` and `crm.objects.owners.read`.
- When ready, set the three `CRM_HUBSPOT_*` values on Bodhinox-Web and Bodhinox-Worker together, after both run this release.
- Before offering it to customers, test with a HubSpot test account using the steps in `docs/deployment/railway.md`.

**Limits**
- Nothing has been checked against a live HubSpot account; the API paths, token errors, phone search and email association id are only tested against a stand-in.
- If HubSpot reports a withdrawn sign-in with wording other than `invalid_grant` or `BAD_REFRESH_TOKEN`, the connection stays active and contacts fail as unreachable in the log instead of alerting admins.
- Contacts that existed before connecting, imports, bulk additions and later changes are not sent.
- A large first-time store or lead sync that creates contacts one at a time sends each of them to HubSpot, one job each.
- Contacts skipped because sending was turned off cannot be retried. Those skipped while the workspace was paused need a manual Try again.
