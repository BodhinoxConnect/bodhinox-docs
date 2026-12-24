# Wave 15: switches, owner actions and limits (PR 225)

## Two-step login for the whole team, and codes by email (v1.4-q)
- **Why:** one member without two-step login is enough to lose a workspace, and owners could not require it. People without an authenticator app had no option.
- **What changes:** owners can require two-step login for everyone. Members get 7 days to set it up; after that, signing in only opens the setup page. People can choose a six-digit code by email, unless the owner allows authenticator apps only. Platform super admins can reset the two-step login of a locked-out member, with a reason recorded in both audit logs.
- **Switches:** `MFA_TEAM_ENFORCEMENT_ENABLED` (web, run time) and `NEXT_PUBLIC_MFA_TEAM_ENFORCEMENT_ENABLED` (web, build time). Off: the only difference is that the `/mfa` page follows the person's language.
- **Owner actions:** check that account emails arrive (`SMTP_URL`, `AUTH_EMAIL_FROM`) and that `AUTH_MFA_ENCRYPTION_KEY` is set on Bodhinox-Web, then set both variables there (the second needs a new build). To turn it off again, unset the variable and run the one-line `UPDATE auth_sessions` statement in `docs/deployment/railway.md`.
- **Limits:**
  - Differs from the plan: switching to "Authenticator app only" after the 7 days have ended gives no new 7 days. People using email codes get the setup page at their next sign-in. During the 7 days the change still starts a new 7 days.
  - A session shortened by the deadline keeps its early end until the person signs in again.
  - A member of several workspaces who lands in one past its 7 days cannot switch to another until two-step login is set up.
  - Email codes add nothing against someone who controls the mailbox; the page says they are weaker.
  - The 11 console reset texts are missing in German, French, Chinese and Arabic.

## "Still interested?" browse reminders (v1.4-b)
- **Why:** signed-in shop visitors who look at products and leave without a cart were never followed up.
- **What changes:** such a buyer gets one WhatsApp message about the last product they viewed. The wait (default 2 hours) counts from their last view. Nothing is sent if they have a cart, ordered, did not agree to marketing, or had a browse reminder in the last 7 days. Store admins set it up in Commerce > Store settings > Marketing.
- **Switch:** `BROWSE_REMINDER_ENABLED` (web and worker), plus each store's own setting, also off. Off: no product view is recorded and nothing is sent.
- **Owner actions:** get a MARKETING template approved that uses `{{1}}` name, `{{2}}` product and `{{3}}` link (without one, only buyers who wrote in the last 24 hours are messaged). Then set the variable on both services and test with one store using the steps in `docs/deployment/railway.md`.
- **Limits:**
  - If the buyer looks again after midnight UTC, the earlier day's job stops without a record and the new day's job sends the message.
  - A buyer who keeps looking gets the message only after stopping for the whole wait.
  - The condition that mounts the cart watcher in the shop layout is tested through its helper, not by rendering the page.
  - A cart report lost because the browser closed is retried only at the next cart change; checkout also makes the cart known.

## WooCommerce abandoned carts, WordPress plugin, and store reminders 2 and 3 (v1.4-c)
- **Why:** WooCommerce shops had order messages but no cart reminders, and Shopify stores could send only one.
- **What changes:** our WordPress plugin sets up the order messages and adds an unticked WhatsApp box to the checkout. Shoppers who tick it and leave get a reminder with a link that restores their cart. Shopify and WooCommerce stores can add reminders 2 and 3. Reminders stop when the customer orders, empties the cart, unticks the box, opts out or is blocked. A customer gets one WooCommerce series at a time, and no reminder from the fourth cart in 24 hours.
- **Switches:** `WOOCOMMERCE_CART_ENABLED` (carts and plugin) and `COMMERCE_FOLLOWUPS_ENABLED` (reminders 2 and 3), each on web and worker. Off: the cart endpoint answers 404, and stores send order messages and one reminder as before.
- **Owner actions:** before `WOOCOMMERCE_CART_ENABLED`, set up a WordPress test site with WooCommerce 9.2 or newer and pass every "must pass" item in `integrations/wordpress/README.md`, with both the classic and the block checkout. Get one approved marketing template with the checkout link, plus one per extra reminder. Then set both variables on both services. Optional: list the plugin on WordPress.org.
- **Choices that differ from the review's suggestions:** the plugin does not fall back to WooCommerce's customer country, because for a guest that usually starts as the shop's own country; it uses the country on the page, or the only country the shop sells to, else none. An older order that is only paid or shipped after the cart began does not stop the reminders.
- **Limits:**
  - **The plugin's PHP has never been parsed or run.** The "WordPress plugin syntax" check on this PR must be green before merging, and it checks syntax only.
  - WooCommerce older than 9.2 gets a notice and no cart reminders; order messages still work.
  - At most 5 carts per shopper session and 60 snapshots an hour per connection address. A busy shop behind a proxy that hides shoppers' addresses must raise the second with the filter `bodhinox_connect_snapshots_per_hour`.
  - An order with both a different phone and a different cart token does not stop the reminders. Shopify's first message still stops only on an order from the same checkout.
  - With no country on the page and several selling countries, a phone number without its country code gets no reminder.
  - New texts are in en, es, ko, pt and hi only. The new settings screens have not been looked at in a browser.

## Optimised marketing delivery (v1.4-e)
- **Why:** Meta is moving marketing templates to its Marketing Messages service.
- **What changes:** admins can turn it on for each WhatsApp number, so marketing templates from campaigns, automations and flows use that service. The campaign page then shows an "Optimised delivery" badge. If Meta refuses the service or one template, that message goes out once by normal delivery. An unclear result is never sent again. If the terms are not accepted (131063), owners and admins get one alert a day. Pressing Check ends a 24-hour pause as soon as Meta says the account is ready.
- **Switch:** `WHATSAPP_MARKETING_API_ENABLED` (web and worker), plus a per-number setting, also off. Off: every template goes to `/messages` with the same body.
- **Owner actions:** accept the Marketing Messages terms in WhatsApp Manager > Overview for each WhatsApp account; confirm with Meta that the service is available for businesses and recipients in India; keep Meta's `disable_marketing_messages_on_cloud_api` off until the account is onboarded. Then set the variable on both services, press Check on one number, turn the setting on and send a test campaign to your own phones.
- **Limits:**
  - Not tested against a real Meta account. Only a narrow set of error codes counts as "service unavailable", because Meta does not document that error.
  - A refused template is remembered for one campaign pass only; each automation or flow send of it makes two requests until Meta accepts it.
  - After a 131063 failure the remaining recipients are still tried and fail; the campaign is not stopped.
  - Alert texts are in English only, and the paused status line does not mention that Check ends the pause.
  - Inbox template sends, campaign test sends and shop sign-in codes stay on `/messages`. Inbox and test sends must move before Meta's dates given in the runbook (13 April 2027 for new accounts, 13 October 2027 for all).

## Automatic best-customer groups (v1.4-i)
- **Why:** shops could not see or target their best, newest or slipping customers.
- **What changes:** every buyer is scored each night on how recently, how often and how much they bought, and put in one group: Champions, Loyal, New, Promising, At risk, Can't lose or Lost. Big spenders is a mark beside the group. Contacts > Segments shows eight cards with counts, a campaign idea and a Create segment button, and "Best customers" becomes a segment condition. A buyer's group also updates shortly after a paid order changes.
- **Switch:** `RFM_SEGMENTS_ENABLED` (web and worker). Off, or before a workspace's first nightly run: nothing is scored, and a group condition is refused with a reason and matches nobody, "not in" included.
- **Owner actions:** set the variable on both services and restart. The groups appear after the first run, from 03:00 workspace time.
- **Differs from the plan (please confirm):** the plan asked for plain fifths. In workspaces with 50 or more buyers, the "how often" cut points no longer fall below the fixed ones (1, 2, 4, 7 orders), so a second order is not scored as "very often" where most people buy once.
- **Limits:**
  - The segment builder on the Ads page does not offer the condition (the plan's exception).
  - During a workspace's very first run, an order paid after that buyer was scored is picked up the next night.
  - Shop email campaigns do not check the condition first: with the switch off or before scoring, such a segment sends to nobody without showing why.
  - A viewer's on-screen count for a "not in" group segment includes everyone; viewers cannot create segments or send.
  - Only the workspace's most used order currency is scored.
  - Switching back on the same day after a rollback needs the clean-up SQL in `docs/deployment/railway.md`.

## For the coordinator
- v1.4-q: a local test database that applied the old 20270221100000 migration must be recreated.
