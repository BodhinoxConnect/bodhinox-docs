# Wave 14: switches, owner actions and limits (PR 224)

## igp-e
Admins can have Instagram comments hidden automatically, per account: comments with a link, comments with one of up to 100 blocked words or emoji, and comments the AI comment replies call spam.
A hidden comment starts no flow, rule, DM or AI draft. It is never deleted. Moderate shows why it was hidden, and an admin can show it again; the app does not hide it a second time.
Review fixes (commit e017c007): both important findings and both nits are fixed. Ordinary sentences such as "Lindo.me manda o preço" no longer count as links. Moderate keeps the notes for every comment on screen, however many were hidden automatically, also after loading more. A comment with an admin action still waiting is now processed normally. The settings API removes duplicate words before applying the 100-word limit.
Two spec gaps are also closed: one emoji can be a blocked word, and a Unified Login account with no stored username hides nothing by the link and word rules, because its own replies could not be told apart.

**Switch:** INSTAGRAM_COMMENT_AUTO_HIDE_ENABLED (default off; also needs INSTAGRAM_ENABLED and INSTAGRAM_COMMENT_MODERATION_ENABLED). Each account's rules are off too until an admin turns them on.

**Migration:** No new migration in this fix round. The batch has four additive ones: 20270220200000_instagram_comment_auto_hide, 20270220200010_instagram_comment_actions_source, 20270220200100_instagram_comment_auto_hide_validate, 20270220200200_instagram_comment_actions_auto_idx (unique index built CONCURRENTLY, alone in its file). No new table.

**Owner actions**
- Before turning the switch on, confirm that an automatically hidden comment should start no automation.
- Decide whether a busy account needs an hourly cap on automatic hides before the switch goes on there. Each matched comment is one Instagram call on that account's token, shared with its comment DMs. There is no cap today; railway.md now says so.
- When turning it on, set INSTAGRAM_COMMENT_AUTO_HIDE_ENABLED=true on both Bodhinox-Web and Bodhinox-Worker, then do the check in docs/deployment/railway.md on a test account, including a link posted as a reply under another comment.

**Limits**
- Link endings that are also everyday words (in, co, me, us, de, fr, es, pt, link, shop, store, site, online, app, top, club, live, page, click) count only before a slash, or at the very end of the comment after a name of four or more characters. This differs slightly from the review's suggested fix, because its 'last token' rule would still have matched its own examples 'love it.co' and 'dm me.us'. So 'myshop.in now' is missed, and a sentence ending in 'lindo.me' is still hidden.
- '.com' always counts, so Portuguese 'Adorei.com certeza' (no space after the full stop) is treated as a link.
- No cap on automatic hides.
- AI spam hiding can try to hide a comment on an Instagram Live, because stored comments have no Live marker; a refusal ends as failed. The link and word rules skip Live.
- Korean blocked words match whole words only, so a word with a particle attached is not matched. This follows the plan.
- The Moderate badges are missing in de, fr and zh, and Arabic has no Instagram section. The required en, es, ko, pt and hi are complete.
- Hiding a reply under a comment is not confirmed on live Meta.
- For the spam-a batch: it should import src/lib/moderation/text-match.ts, whose hasLink rule changed as described above and whose normalizeBlockedWords now accepts one emoji.

## spam-a
The WhatsApp inbox gets a Spam view. Agents can mark a chat as spam or take it out again, and admins can turn on rules: links from unknown numbers, blocked words, repeated text.
A spam chat leaves the normal views, counts and alerts. It gets no bot, AI or marketing message. Messages are kept, and STOP/START and order and payment notices still work.
Contacts the business already knows are never moved automatically. "Not spam" replays nothing, but reopens a closed chat if the customer wrote while it was in Spam.
Admins can also block or unblock a customer on WhatsApp itself, behind a separate switch.
All six important review findings are fixed (commit 30ba0e05, pushed): false link matches, our own tracked chat links, automations waiting for an answer, hidden closed chats, marketing to spam chats, and queued AI replies.

**Switch:** WHATSAPP_SPAM_PROTECTION_ENABLED (spam) and WHATSAPP_BLOCK_USERS_ENABLED (Block on WhatsApp). They are independent, both off by default, and must be set on web and worker.

**Migration:** No new migration in this round. The batch's five additive migrations, 20270220600000 to 20270220600200, are unchanged.

**Owner actions**
- Before turning on Block on WhatsApp, try block and unblock on a real number, including one that is also used in the phone app (coexistence). The steps are in docs/deployment/railway.md.
- Turn each switch on for both Bodhinox-Web and Bodhinox-Worker when ready, then choose the rules in Settings > Inbox. Every rule is off until chosen.
- Decide when to build the optional AI spam check: docs/backlog/ai-follow-ups-2026-12-06.md, item 7.

**Limits**
- The optional AI spam check is not built. Only its reason code and label exist, and it now has a backlog entry.
- Whether Meta's block call works on coexistence numbers is unchecked.
- A bare domain with an everyday-word ending and no path, such as 'visit win.shop', is not treated as a link. This avoids moving real customers to Spam.
- If the customer edits their own words in a chat link message, only words and links that are still in the link's current prefilled text are ignored.
- Campaigns started by staff still go to contacts whose chat is in Spam.
- The button clicks and block-status polling are covered by hook tests without a browser. There is no Playwright test for the Spam view.
- A closed chat that a rule moved to Spam always reopens on 'Not spam', even if someone closed it while it was in Spam.

## v1.4-p
Once switched on, people get an email when their account is signed in from a new device, with a "This wasn't me" link that ends every session and forces a new password.
Workspace owners can turn on "Approve new devices": a sign-in from an unknown device is refused until the person confirms it through a 10-minute email link, then signs in again.
The device list shows IP address and country. Owners and admins can see and sign out sessions of members with a lower role.
Review fixes (commit f4d8c968, pushed): the migration is now split so each file locks one busy sign-in table; alert emails are capped at 5 per person in 24 hours; about 50 unapproved devices without a session are kept per person; a database error before sending no longer loses an alert.
One deliberate difference from the review's suggestion: a device over the daily alert limit stays "owed" instead of being marked as alerted, so its alert goes out at a later sign-in from that device.

**Switch:** LOGIN_DEVICE_ALERTS_ENABLED (web and worker) and NEXT_PUBLIC_LOGIN_DEVICE_ALERTS_ENABLED (web build). Both are off by default.

**Migration:** Five additive files, one busy table each, with lock_timeout 5s: 20270220400000_login_device_alerts (auth_known_devices), 20270220400010_account_security_settings, 20270220400020_auth_sessions_device, 20270220400030_auth_verifications_device_links, 20270220400100_login_device_alerts_validate. They must be applied before web and worker deploy. The split goes one step further than the review asked: account_security_settings has its own file because its foreign key locks accounts.

**Owner actions**
- Before turning it on: confirm that account emails arrive (SMTP_URL, AUTH_EMAIL_FROM and APP_URL on web and worker) and that the X-Real-IP check from v1.4-o has passed.
- Optional: set GEO_COUNTRY_HEADER on Bodhinox-Web, only behind an edge that overwrites that header; without it the country is blank.
- Warn customers first: everyone gets one alert email at their next sign-in after the switch goes on.
- Turn on LOGIN_DEVICE_ALERTS_ENABLED=true on web and worker, and NEXT_PUBLIC_LOGIN_DEVICE_ALERTS_ENABLED=true on web, which needs a new web build.

**Limits**
- Only the country is shown, not the city: there is no GeoIP file.
- A sign-in that needs approval is refused instead of held; the person signs in again after approving.
- Turning approval on does not end existing sessions; they run until they expire.
- An approval belongs to the person and browser, so it counts in all their workspaces. An invited member joining a workspace with approval on must approve their first device too.
- Owners and admins see only sessions that are in their workspace at that moment; one switched to another workspace is not listed.
- A script or app that does not send its device_token back counts as a new device at every sign-in; the alert cap limits the emails it causes.
- auth_sessions.device_id has no index, so deleting a device row scans auth_sessions; that table is small because sessions last 7 days.

## v1.4-a
Shops can send up to three abandoned cart reminders instead of one, each with its own wait and marketing template. A reminder can carry a percent discount code that works once and then ends.
The series stops as soon as the customer orders, empties the cart, opts out or is blocked, or an agent takes over the chat. An unclear send is never repeated unless an admin picks Send again.
Review fixes (commit f92d103c): a reminder without a code now refuses a template that uses {{3}} or {{4}}, both when saving (error text in en/es/hi/ko/pt) and when sending (template_refused).
When an admin marks an unclear reminder "It was sent" in Needs review, the step is now recorded as sent, the review count clears and the series goes on; nothing is re-sent.
The code comment and docs now say the discount codes are single-use but not tied to the customer, and the runbook explains how to stop one early.

**Switch:** CART_REMINDER_SERIES_ENABLED (exactly `true` on web and worker; default off)

**Migration:** No new migration in this fix. The batch has five additive ones, 20270220500000 to 20270220500100, which must be applied before web deploys.

**Owner actions**
- Create and get approved one MARKETING WhatsApp template per reminder; use {{3}} (code) and {{4}} (hours) only in templates for reminders that give a discount
- Confirm it is fine that a cart link stays open up to 7 days from the cart's start (default 24 hours) when a series is running
- Set CART_REMINDER_SERIES_ENABLED=true on Bodhinox-Web and Bodhinox-Worker, then run the one-store test in docs/deployment/railway.md before turning it on for everyone

**Limits**
- For the PR body, finding 3 left as is (the reviewer called it acceptable): with the switch off, the Marketing settings tab still makes one GET that answers enabled:false. Removing it would mean making a prerendered page dynamic and passing the switch through four components
- With the switch off, marking a single cart reminder as "It was sent" runs one extra database statement that changes nothing
- A made code can be used by whoever enters it first, and stopping one early needs SQL as the database owner (documented in railway.md)
- If an admin removes a step from the series while that step is unclear, marking it "It was sent" does not clear it from the card's 30-day count
- Any non-cancelled order by the same contact since the cart began ends the series, including an imported order dated at import time
- Made coupons and reminder rows are never deleted; a data-retention entry is still owed if volume grows
- ar, de, fr and zh have no Commerce section on this base, so no text was added there
- The settings card was checked by markup tests only, not opened in a browser

## v1.3-k
Each salesperson or team can have their own WhatsApp link and QR code, and the chats it brings are given to them.
In the default mode, flows and the AI really do answer first now. The person gets the chat as soon as the AI hands over, skips or fails, without waiting for the customer's next message. 'Always' mode takes the chat at once.
Admins can create links for every teammate or team in one go, print a QR sheet and see results per person and team. Members see their own links in Profile.
The website button records which page the click came from.
Review fixes are in commit ae74ffbc. Both important findings and all four nits are handled. The running-flow and report nits were solved with clearer text in five languages, not with a behaviour change.

**Switch:** CHAT_SOURCE_TRACKING_ENABLED (web and worker), plus the build variable NEXT_PUBLIC_CHAT_SOURCE_TRACKING_ENABLED. Both are off by default, and with them off chats are routed as before.

**Migration:** 20270220300000_chat_link_assignment and 20270220300100_chat_link_assignment_validate. Both are additive, and this fix did not change them.

**Owner actions**
- Decide: when a customer sends an 'Always' team link again, should a current owner who is already in that team keep the chat? Today it passes to the next teammate.
- Correct the v1.3-k note in the master plan: on WhatsApp the AI replies a few seconds later in its own job, so the link waits for that job.

**Limits**
- If the AI reply job stops with an unclear send (shown for reconciliation), the chat stays unassigned until the customer's next message.
- If the customer sends a photo or voice note within the few seconds the AI waits, the link assigns the chat at once and the AI does not answer the earlier text.
- While a default-mode link waits for the AI, the routing rules wait too. Chats without such a link are routed at once, as before.
- An 'Always' link does not stop a flow that is already running. The help text now says so.
- The report groups all past chats under whoever the link belongs to now. The report text now says so.

## igp-f
Khaga can draft Instagram flows (comment-to-DM, story, keyword) when AI_FLOW_GENERATOR_INSTAGRAM_ENABLED is on and the workspace has Instagram. This commit fixes the review findings: Instagram text over the 1000-byte limit is now reported so the corrective retry shortens it, the new channel label no longer shows with the switch off, public comment replies are cleaned more carefully, and the 409 message now says what to do.

**Switch:** AI_FLOW_GENERATOR_INSTAGRAM_ENABLED=true (web only, default off; needs INSTAGRAM_ENABLED and a complete Instagram config)

**Migration:** none

**Owner actions**
- Turn on AI_FLOW_GENERATOR_INSTAGRAM_ENABLED when ready.

**Limits**
- Only en, es, ko, pt and hi carry the AiFlowGenerator strings; de, fr, zh and ar have no such namespace, as before this batch.
- The new Channels.errors.channel_turned_off string was added in en, es, ko, pt and hi only; the other locales fall back to the existing behaviour.
- There is no automated client test for the dialog (POST body carries the channel, AI card hidden on Instagram when GET lists only WhatsApp).
- The review's nit about all-caps domains: bare domains are matched only when the ending is all-lowercase or all-uppercase, so 'Gracias.Te' stays intact but a mixed-case 'Shop.Com' is not stripped.
- The route test's plan case (402-style plan_required message) is not asserted separately; only the turned-off wording is.
