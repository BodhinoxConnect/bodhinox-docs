# Wave 22 results (2026-12-18)

Integration branch: `feat/wave-22` (BodhinoxConnect/bodhinox_chat), batches merged in order v1.5-g then v2.1-j. Based on main after wave 21 (PR 231).

## v1.5-g: AI takes the order (`feat/v1-5-g`)

**Switch:** `AI_ORDER_TAKING_ENABLED` (web and worker, default off). Needs `AI_SELLING_ENABLED` and `AI_RICH_REPLIES_ENABLED` on, plus a per-agent "Payment links up to" limit (`order_max_minor`).

**Migrations:** 20270228100000_ai_order_taking, 20270228100010_orders_source_ai, 20270228100100_ai_order_taking_validate, 20270228100110_orders_source_ai_validate (all additive; `orders_source_check` is a superset of main's list plus `ai`).

**Owner actions:**
- Before switching `AI_ORDER_TAKING_ENABLED` on, confirm that AI orders should be priced like manual orders: no delivery address is collected and no shipping charge is added, so a store with shipping rates is paid less than its own checkout would charge, and staff must ask for the address after payment.
- When an AI reply does not go out, its order is closed and owners and admins get the existing "checkout link failed" notification with reason "other". Expect these notifications while the switch is on.

**Limits:**
- A replay after an unknown Razorpay create uses the existing reconcile: looks up the link at Razorpay by reference and adopts it; only if none exists is it created again (a duplicate reference is refused by Razorpay and adopted). Database test covers both paths.
- An order is closed after a failed send only when this turn created the link. A link found from an earlier attempt is never closed (it may already be with the customer); that order is released only by the hold expiry job.
- Automation trigger filters (EVENT_ORDER_SOURCES) do not include `ai`; only the label was added.
- A replay that finds the AI order paid returns no plan, so the model's plain text goes. Expired or cancelled orders get the cart link.
- The follow-up's last check uses engineSendText's beforeSend (optional field added to SendTextArgs in src/lib/automations/meta-send.ts).

## v2.1-j: CRM call log (`feat/v2-1-j`)

**Switch:** no new env switch. Uses `WHATSAPP_CALLING_ENABLED` (existing), the provider's CRM switch, and per-connection `log_calls` (default false) and `call_recording_links` (default false).

**Migration:** 20270228200000_crm_call_log (additive: column UPDATE grant, function `queue_crm_call_log()`, trigger `whatsapp_calls_crm_call_log`).

**Owner actions:**
- Before customers turn Log WhatsApp calls on for HubSpot, check live whether HubSpot accepts a call activity with the current contacts scopes. If it answers 403, every call row ends Failed until the calls scope is added to the HubSpot app (see railway.md).
- Do the live checks in railway.md with test accounts for each CRM. Zoho Calls fields and the LeadSquared activity time zone have not been checked live.
- If WhatsApp calling is already on in production, the two new admin switches (Log WhatsApp calls, Add a recording link) appear on the CRM card as soon as this merges. Both default off.

**Limits:**
- Needs review still shows no person for an unclear CRM chat_log send from v2.1-i (key holds a message id). Only call_log was fixed.
- With calling off, a PATCH carrying log_calls answers 503 not_enabled (was 400), and a PATCH mixing log_calls with other fields is refused.
- crm-card.tsx: setCallLog merged with setPush into one setSwitch helper (setChatLog stays separate because it confirms first).
- An older worker redeployed finishes queued call_log jobs without logging them; wait until none is left if those activities should be kept.
