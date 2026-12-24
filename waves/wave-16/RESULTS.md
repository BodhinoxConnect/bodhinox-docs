# Wave 16: switches, owner actions and limits (PR 226)

## Login phones and two-step codes on WhatsApp (v1.4-r)
- **Why:** members without an authenticator app could only use email codes.
- **What changes:** owners and admins can set a login phone for a member (Settings > Team > member menu). The member confirms it on `/mfa` with their password and a code, then gets sign-in codes on WhatsApp from a number Bodhinox owns. A changed number does not take over until the member confirms it. Removing a number stops its codes at once; the member then signs in with a recovery code.
- **Switches:** `MFA_WHATSAPP_CODE_ENABLED` (web, run time) and `NEXT_PUBLIC_MFA_WHATSAPP_CODE_ENABLED` (web, build time), plus the `SYSTEM_WHATSAPP_*` settings. Off: no login phone can be set and no code is sent; two error answers differ slightly (`mfa-enroll` with method whatsapp is 404 instead of 400, and `mfa-email-send` with target new-number gives 404 or 400).
- **Owner actions:**
  - Set up a WhatsApp number Bodhinox owns, not connected to any workspace, with a payment method, and get one AUTHENTICATION template with a copy-code button approved.
  - Set `SYSTEM_WHATSAPP_PHONE_NUMBER_ID`, `SYSTEM_WHATSAPP_TOKEN` and `SYSTEM_WHATSAPP_OTP_TEMPLATE` on Bodhinox-Web (optional: `SYSTEM_WHATSAPP_OTP_LANGUAGE`, `SYSTEM_WHATSAPP_OTP_HOURLY_LIMIT`), then both switches, and rebuild web.
  - Send one real test code as described in `docs/deployment/railway.md`.
- **Limits:**
  - No real message has been sent through Meta yet; only Meta's documented format was followed.
  - Codes to unconfirmed numbers have their own limits: 3 a day per number, 5 per person, 20 per workspace, and a tenth of the hourly cap on top of it (a cap of 500 means at most 550 messages an hour). Confirmed numbers: 10 a day per person.
  - Someone can still use up the 3 daily codes to an unconfirmed number, or the hourly limit for new numbers. That delays setting up, never signing in.
  - If the server dies during a send, requests in the first 10 seconds wait, and the code is then reported as not delivered.
  - German, French, Chinese and Arabic have the sign-in, two-step page and team rule texts only; the login phone dialog is in en, es, ko, pt and hi.

## Allowed IP addresses (v1.4-s)
- **Why:** owners could not limit where their workspace may be opened from.
- **What changes:** an owner can allow sign-in only from up to 50 IP addresses or ranges (IPv4 and IPv6), and can apply the same list to API keys. From any other address, sign-in, session refresh and workspace switch are refused with a clear reason, and an open session stops working within a minute. An owner cannot save a list that excludes their own current address. A platform super admin can turn off the list of a locked-out workspace; both audit logs record it. Shop pages, Meta webhooks and incoming webhook links are not affected.
- **Switches:** `IP_ALLOWLIST_ENABLED` (web, run time; works only with `RATE_LIMIT_REAL_IP_ENABLED=true`) and `NEXT_PUBLIC_IP_ALLOWLIST_ENABLED` (web, build time). Off: no change and no extra query on any request.
- **Owner actions:**
  - Run the forged `X-Real-IP` check in `docs/deployment/railway.md` (v1.4-o section) and write the result there. Set `RATE_LIMIT_REAL_IP_ENABLED=true` only if it passes.
  - Then set both switches on Bodhinox-Web and rebuild. Compare "Your address now" from two networks.
  - Do not unset `RATE_LIMIT_REAL_IP_ENABLED` while lists are in use: that turns off every workspace's list without telling the owners.
- **Limits:**
  - The code cannot verify the edge itself; it relies on the owner doing the header check first.
  - A list change, or a super admin turning a list off, can take up to 60 seconds to reach other web replicas.
  - Platform admins are subject to their own workspace's list. If it locks them out, another super admin on an allowed address must turn it off, or the variable must be unset.
  - A person at a refused address cannot sign out from there. The session works again if that machine later gets an allowed address.
  - Token (mobile) clients get 403 `ip_not_allowed` on a refused refresh, with the token left usable. How a mobile client handles that has not been checked.
  - A user reported that one Railway edge location sometimes puts a 152.55.x.x address in `X-Real-IP`. People coming through it would be refused. Documented, not handled in code.

## Cash on delivery confirmation for WooCommerce (v1.4-d)
- **Why:** only orders of the Bodhinox shop could be confirmed; WooCommerce shops had to call their cash on delivery buyers.
- **What changes:** an admin can turn it on per WooCommerce store. The buyer of a new COD order gets one WhatsApp question with confirm and cancel buttons, even without an earlier chat. The answer is saved on the order and written back to WooCommerce through the plugin (now 1.1.0) as an order note, plus, for a cancel, the status the admin chose.
- **Switch:** `WOOCOMMERCE_COD_CONFIRM_ENABLED` (web and worker, with `EXTERNAL_ORDERS_ENABLED`), then one switch per store. Off: nothing is asked. A WooCommerce order whose payment method changes drops its COD answer in either position, but no order has one yet.
- **Owner actions:**
  - Set `EXTERNAL_ORDERS_ENABLED=true` on web and worker first.
  - Get one approved Utility template with exactly two quick-reply buttons (first confirms, second cancels) and choose it under Commerce > Settings > Notifications as the COD confirmation.
  - Update each WooCommerce store to plugin 1.1.0 and complete the cash on delivery part of `integrations/wordpress/README.md` on a test store.
  - Set `WOOCOMMERCE_COD_CONFIRM_ENABLED=true` on Bodhinox-Web and Bodhinox-Worker, then turn it on per store.
- **Changed while combining:** wave 15 now records and answers a cash on delivery tap in a Spam chat for every order. This batch had its own version for WooCommerce that stored the answer but sent nothing. The bundle keeps one path: the answer is saved, goes to the store, and the buyer gets the one thank-you.
- **Limits:**
  - **The plugin's PHP has not been run**, and nothing has been tested against a live store. The "WordPress plugin syntax" check on the PR must be green before merging; it checks syntax only.
  - Shops that put COD orders on hold are never asked, and orders older than 24 hours are never asked.
  - If the shop changes the payment method away from COD and back, the order is not asked again. A late tap on the old message only reaches the chat.
  - For Bodhinox shop orders, a tap on a template button still only reaches the chat, as today.

## Win-back messages and reorder reminders for store orders (v1.4-j)
- **Why:** shops had no automatic message for buyers who stopped ordering, and store orders had no reorder reminder.
- **What changes:** a store can send one approved marketing template to a buyer whose last paid order has just become N days old, with an optional single-use discount code. It can also send a reorder reminder N days after a Shopify or WooCommerce order ships.
- **Switch:** `WINBACK_REMINDERS_ENABLED` (web and worker). Win-back also needs `RFM_SEGMENTS_ENABLED`; the reorder reminder also needs `EXTERNAL_ORDERS_ENABLED`. Off: nothing is scanned or sent.
- **Owner actions:** have an approved MARKETING win-back template and an approved MARKETING reorder template ready. Set the variable on both services and run the owner test in `docs/deployment/railway.md` with one store before other stores turn it on.
- **Limits:**
  - The worker cannot change or end an existing code. After "Send again" with a new code, the old one stays valid for its last hours (under 24).
  - The scan waits only when the workspace has no connected number at all. With several numbers, a buyer tied to one disconnected number is skipped for good.
  - A win-back message can still go to a past buyer of a store that was disconnected, and newer orders in that store are no longer seen.
  - With win-back on and a broken template or closed shop, saving the card asks to fix it or turn win-back off, also when only the reorder days change.
  - Arabic, German, French and Chinese have no win-back texts, like the rest of the Marketing settings section.

## A/B test of campaign messages (v1.4-l)
- **Why:** teams could not compare two messages in one campaign.
- **What changes:** half of a WhatsApp campaign's contacts get version A and half version B; nobody gets both, also after pause, resume or retry. The campaign page shows results per version (funnel, clicks, orders, sales), and the recipients table and CSV name each person's version. Analytics > Templates counts each recipient under the template they got.
- **Switches:** `CAMPAIGN_AB_TEST_ENABLED` (web and worker, run time) and `NEXT_PUBLIC_CAMPAIGN_AB_TEST_ENABLED` (web, build time). Off: campaigns send as before.
- **Owner actions:** set `CAMPAIGN_AB_TEST_ENABLED=true` on Bodhinox-Web and Bodhinox-Worker and `NEXT_PUBLIC_CAMPAIGN_AB_TEST_ENABLED=true` on Bodhinox-Web, then redeploy web so the build picks it up.
- **Limits:**
  - Reports with one row per campaign still name version A's template.
  - Duplicating an A/B campaign copies version A only.
  - No winner is named; a note appears when a version has fewer than 100 people.
  - A test cannot use a template that is still waiting for approval.
  - Media is protected while the campaign is scheduled, sending or paused. After it finishes the file can be deleted, and a later "Retry failed" for that version would then lack it.
  - The browser test schedules and cancels the campaign; sending is covered by database tests with Meta faked.
  - **Do not go back to an earlier release while an A/B campaign still has unsent recipients**: older code ignores the versions.
