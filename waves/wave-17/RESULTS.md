# Wave 17 results (2026-12-17)

PR: https://github.com/BodhinoxConnect/bodhinox_chat/pull/227, branch feat/wave-17. Not merged yet when this was written. Every switch is off by default. 13 migrations, 20270223100000 to 20270223400110.

## Hold back people for the winner of an A/B campaign (v1.4-m)
- **Why:** an A/B campaign showed which version did better only after everybody had already received one.
- **What changes:** when creating an A/B campaign, a member can hold back 10 to 50% of the audience. After a chosen wait, the version with more reads, link clicks or replies goes to the held people automatically; a tie goes to A. If the sample is too small, or the winner's template or offer cannot be sent, the campaign's creator is alerted and a member picks Send A or Send B on the campaign page. Nobody gets two messages. Retry failed leaves out failed people of a losing version that Meta refuses.
- **Switch:** no new one. It is part of `CAMPAIGN_AB_TEST_ENABLED` (web and worker, run time) and `NEXT_PUBLIC_CAMPAIGN_AB_TEST_ENABLED` (web, build time). Off: no one is ever held back.
- **Migrations:** six additive, `20270223100000` to `20270223100110`.
- **Owner actions:**
  - To switch on: set `CAMPAIGN_AB_TEST_ENABLED=true` on web and worker and `NEXT_PUBLIC_CAMPAIGN_AB_TEST_ENABLED=true` on web, then redeploy web.
  - Deploy both services before anyone creates a campaign that holds people back.
  - Do not go back to an earlier release while any recipient is `held` (query in `docs/deployment/railway.md`).
- **Limits:**
  - If Meta paused a template but that status has not reached us yet, a retry can still pause the campaign until the status is updated.
  - The new screens were not checked in a browser.
  - New texts exist in en, es, ko, pt and hi only, not ar, de, fr or zh.
  - With the switch off, a campaign already waiting for a manual choice cannot be decided by hand; it waits, or can be ended with Cancel remaining.

## Results of shop automations (v1.4-k)
- **Why:** a shop could not see which automatic messages bring orders back, or what they cost.
- **What changes:** Commerce > Shop reports gets an Automations table for admins and owners, with a CSV download: messages sent and failed, orders, revenue, estimated message cost and recovery rate for cart reminders 1 to 3, browse, win-back, reorder, review, cash on delivery and Shopify/WooCommerce messages. Each order is credited once, to the last message before it.
- **Switch:** `SHOP_AUTOMATION_RESULTS_ENABLED` (web only, exactly `true`). It also decides whether "It was sent" in Needs review settles a win-back message or the single cart reminder. Off: no panel, no extra request, Needs review as before.
- **Migrations:** none.
- **Owner actions:**
  - Once this release is live on web **and** worker, set `SHOP_AUTOMATION_RESULTS_ENABLED=true` on Bodhinox-Web and restart it.
  - Open Commerce > Shop reports for the last 30 days, compare Automations with one cart recovery you know, and check that the CSV totals match.
- **Limits:**
  - A win-back or single cart reminder confirmed while the switch was off stays counted as unclear.
  - A confirmed send has no chat message of its own. If another bot message reached the same customer in the 10 minutes before the confirmation was recorded, the report can use that one's time and cost.
  - After "Send again" without a chat record, the message is dated by the first attempt.
  - Message cost is an estimate from the workspace's own last-30-day Meta rates; unknown costs are shown as unknown.
  - If a store rule's template was changed after a message went out, that message is matched by time only.
  - On a freshly bulk-loaded test table without database statistics, the previous version of the query appeared to run for over 5 minutes. With statistics both versions were fast; production tables normally have them.

## A shop's own web address (v1.4-f)
- **Why:** sellers want their shop at their own address, not `/s/<handle>`.
- **What changes:** a seller adds an address they own (`shop.brand.com`) in Commerce > Online store and proves it with a DNS record. Staff connect it in Railway and activate it in Platform > Shop web addresses. On that address only that shop exists; old `/s/` links redirect to it, and links in messages, tracking links and the sitemap use it. Staff can release a proven address, with an audited reason, so its new owner can claim it.
- **Switch:** `SHOP_CUSTOM_DOMAIN_ENABLED` (web and worker), with the optional list `SHOP_APP_HOSTS`.
- **Behaviour with it off: one change.** The return address after a Razorpay payment in the themed checkout (`/s/<handle>/checkout/<token>/done`) is now accepted; before, it was refused. Also, the locked Online store page of a plan without the feature makes one extra request, which answers 404 and shows nothing.
- **Migration:** one additive, `20270223300000_shop_domains` (a table with forced RLS and five functions).
- **Owner actions:**
  - **Before turning it on**, list every host name the app is reached by (Railway domains, Meta, Razorpay, Shopify, WooCommerce, Google, webhooks) and put any extra ones in `SHOP_APP_HOSTS`. While it is on, unknown host names answer 404.
  - Set `SHOP_CUSTOM_DOMAIN_ENABLED=true` on both Bodhinox-Web and Bodhinox-Worker, then restart them.
  - For each seller: add the custom domain in Railway, type its records into Platform > Shop web addresses, wait for the certificate, then press Activate.
  - Before activating the first seller, check redirects and pages on one real address behind Railway. This was only tried on the development server.
  - When an address has a new owner, check who controls its DNS before pressing Release.
- **Limits:**
  - Product links in the Meta catalogue and in AI answers keep the `/s/` address on purpose and redirect.
  - After a handle change, other web replicas can take up to 60 seconds to follow. In that minute the shop's address answers 404 there, or shows another shop that took the old handle.
  - The new screens stay in English in German, French, Chinese and Arabic.
  - Railway allows 20 custom domains per service on the Pro plan, and staff connect each address by hand.

## Voice notes written out as text (v1.5-a)
- **Why:** staff had to listen to every voice note, and could not search or translate them.
- **What changes:** customer voice notes on WhatsApp and Instagram appear as text under the audio in the team inbox, in the language spoken. Staff can press Transcribe on older or failed notes, translate the text, and find spoken words in message search and the inbox list search. Only staff see the text; nothing is sent to customers, and automations and AI agents do not read it.
- **Switches:** `VOICE_TRANSCRIPTS_ENABLED` (web and worker), then "Voice notes as text" per workspace on the AI page (off by default). Off: nothing is written out, and `/api/ai/settings` does not mention transcripts.
- **Migrations:** six additive, `20270223400000` to `20270223400110`. `20270223400000_message_transcripts` was edited before any deployment, so a local or test database that already applied the old version must be rebuilt.
- **Owner actions:**
  - Choose a speech-to-text provider and set `AI_TRANSCRIBE_PROVIDER` (`openai` or `gemini`), `AI_TRANSCRIBE_API_KEY` and, for Gemini, `AI_TRANSCRIBE_MODEL` on both Bodhinox-Web and Bodhinox-Worker.
  - Set `VOICE_TRANSCRIPTS_ENABLED=true` on both, then turn on "Voice notes as text" for a test workspace.
  - Send one real voice note and check its text before offering the feature to customers.
- **Limits:**
  - No real speech provider has been called yet; all tests use a fake one.
  - An open chat waits at most 2 minutes for a new note's text; after that it shows on refocusing the tab or reopening the chat.
  - "Just arrived" uses the device's clock, so a clock more than 2 minutes fast misses the automatic update.
  - Website chat voice notes are not written out automatically, but an open chat still checks for up to 2 minutes after one arrives.
  - Transcripts have no full-text index; each search reads the workspace's transcripts once (about 50 ms for 5,000 notes).

## What an AI agent does when it does not know (v1.5-c)
- **Why:** when an agent could not answer, the customer heard nothing specific and the admin could not choose who takes over.
- **What changes:** per AI agent, an admin chooses what the customer gets (nothing, the workspace holding message, or the agent's own text) and who gets the chat (the person in the AI settings, a named person, the last person who handled the customer, or the team queue). The message goes out at most once per customer message, then the chat is paused and handed over. An unclear send appears in Needs review; "Mark not sent" closes it and nothing is sent again.
- **Switch:** `AI_FALLBACK_MESSAGE_ENABLED` (web and worker). Off: agents hand over as before.
- **Migrations:** none.
- **Owner actions:**
  - When ready, set `AI_FALLBACK_MESSAGE_ENABLED=true` on Bodhinox-Worker first, then on Bodhinox-Web. Then run the check in `docs/deployment/railway.md`.
  - Before redeploying any release older than this one, remove the five new `handoff_rules` keys with the SQL in `docs/deployment/railway.md`. Older code otherwise ignores all of an agent's hand-over rules.
- **Limits:**
  - After the hand-over message the chat leaves the inbox Waiting view and the dashboard's waiting count, because the message counts as a reply. The pause, the assignment or the alert still point staff to it.
  - An away message after an unclear hand-over send should not go out, because the chat is paused; this was read in the code and has no test.
  - After a worker crash the reason for the hand-over is lost, so the chat goes to the person in the AI settings, not to the agent's own choice.
  - The older model-failure holding message still has the same crash gap; it is outside this batch.
