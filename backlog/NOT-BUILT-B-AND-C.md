# Not built yet: the list for System B and System C

31 December 2026. Only what is **not** built. The owner, 31 December 2026: from now on the backlog features are built by System B and System C.

Sources: the version plan of 14 December 2026, the 385 backlog features, and a check against the code of System A. Nothing was tried in the running app.

## In short

| | System B | System C | Total |
|---|---|---|---|
| **Backlog features to build** | **162** | **123** | **285** |
| Small (a few days) | 69 | 25 | 94 |
| Medium (1 to 2 weeks) | 57 | 68 | 125 |
| Large (several weeks) | 24 | 27 | 51 |
| Not sized, plan as medium | 12 | 3 | 15 |
| Open parts of the version plan | 23 | 6 | 29 |
| Small open jobs | 5 | 4 | 9 |

**Not in these lists, because it is done or being finished:** everything of System A (waves 1 to 57 and backlog A01 to A07) and 25 backlog features of System B that are live. The full list with states is [ALL-FEATURES.md](ALL-FEATURES.md).

## Who builds what

| System | Areas |
|---|---|
| **System B** | Campaigns, selling and payments, Instagram, ads, forms, reports, integrations, link page, setup and billing. As before |
| **System C** | Inbox and team, contacts, chatbots and flows, AI, channels. New: these were the areas of System A. The batch names stay (A08 to A51), so old notes still fit |

The split is by area, so the two do not change the same files at the same time.

## Before you start

1. **Wait until System A has merged its line into `main`** (order in [MERGE-LIST.md](../MERGE-LIST.md)), then start each branch from the new `main`. System C also needs A07 in `main` before batch A08.
2. Look up each feature in the code first. Take off what exists already.
3. The rules in [README.md](README.md) and [BUILDING.md](../BUILDING.md) stay: a switch that is off, tests, a second review, a page per batch, new migration dates later than the newest in `main`.
4. "You decide first" means the owner: it costs money, needs an outside company, or changes prices or privacy.

## System B: finish first

Built, waiting for the owner's merge: 81 faster campaign sending (369), 70 messages Meta holds (379), 312 campaign reports (364). Also 368, campaigns follow the member's channels. System A prepares them on `a/sync/other-b`.

## System B: backlog features (162)

### B03: Bookings and other selling (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 344 | Web pages that open inside WhatsApp (webviews) | No setting to open your own web page inside WhatsApp. | WA | M | talk to the other system: shared files |
| 353 | Sell paid community access | Cannot sell paid access to a Telegram or Discord group. | IG | M | You decide first |
| 356 | Third-party catalogue app sharing | No connection to an outside catalogue app such as QuickSell and no handling of catalogue access requests. | WA | M |  |
| 343 | Seller payouts to bank with statements | No payouts, bank statements, KYC checks, payout emails or fee and tax breakdown inside our product; those live in Razorpay. | IG | M | You decide first |
| 358 | Tag shop products in posts and reels | Cannot tag shop products in posts or reels (the product does not publish Instagram posts). | IG | M |  |

### B05: Campaigns: more message types (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 69 | Broadcast messages on Instagram | Plain text only (no images or buttons), cannot reuse a flow, send now only, and no starter DM to grow the list. | IG | M |  |
| 93 | Send polls | No WhatsApp polls, in campaigns or through the API. | WA | M | Checked in batch B05: not possible at Meta today |
| 94 | Send utility and OTP messages without creating a template | No Direct Send without a template. | WA | M |  |
| 80 | Email sending from the same tool | Send from your own email domain, drag-and-drop email builder, open, delivery and bounce reports, general email automation | Both | M | You decide first |
| 91 | Points, leaderboards and refer-a-friend rewards | No points for engaging on Instagram, no public leaderboard, no fake-account filtering. | IG | M | You decide first |

### B06: Reports: team, customers and spend (1)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 322 | Customer satisfaction survey and score | Survey sent when a chat is closed, satisfaction score and report | Both | M | talk to the other system: shared files |

### B07: Reports: clicks, bots and posts (3)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 324 | Build your own funnel reports | You cannot chain your own steps into a funnel or open the chats behind a figure. | WA | M |  |
| 325 | Results for each post, reel and story | No views, saves, shares or story link taps from Instagram, and no filters for reels or stories. | IG | M |  |
| 328 | Hashtag monitoring | No hashtag search or monitoring. | IG | M | talk to the other system: shared files |

### B08: Instagram: triggers and account safety (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 270 | Comment on a post or reel sends a DM | Add a post by pasting its link; queue several "next post" automations (old comments are built) | IG | M | talk to the other system: shared files |
| 271 | Story reply or reaction sends a DM | No "next story" option; cannot limit to a chosen emoji (reactions are all on or all off); nothing for question stickers or a separate automation per link sticker; story IDs are typed by hand (no picker); behaviour on Highlights not confirmed. | IG | M | talk to the other system: shared files |
| 272 | Comments during a Live send a DM | No public reply on a Live comment (DM only). Not yet confirmed on a live Instagram account. | IG | M? | talk to the other system: shared files |
| 262 | Automatic slow-down to protect the account | No spacing messages out to look less like spam, no special handling for viral spikes and no automatic pausing of automations when the account is limited. | IG | M |  |
| 267 | Warnings when Instagram limits you or an automation fails | No warning that Instagram is restricting messages or blocking public replies, nothing about blank messages or when sending will resume, and no email when an automation stops or errors. | IG | M |  |
| 268 | Log of each comment and why it was skipped | No single list of every comment showing whether the reply and DM went out and why a comment was skipped. | IG | M | talk to the other system: shared files |

### B09: Instagram: richer messages, and link page (7)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 252 | Send pictures, video, PDF, cards and carousels | Cannot send several pictures in one go, the saved library does not hold PDFs or voice notes, and cannot share one of your own posts. | IG | M |  |
| 260 | Links open straight in the shopping or video app | Links in DMs are not made to open directly in the Amazon, YouTube or other app. | IG | M |  |
| 261 | Product cards with name, price and link in DMs | Name, picture and price are typed by hand; they are not pulled from your product list. | IG | M? | talk to the other system: shared files |
| 258 | Giveaway and contest entry flow | The ready template stops at "you are entered": the reward step is for you to add. No automatic winner picking. | IG | M? | talk to the other system: shared files |
| 297 | Customise page design and address | No video backgrounds, cannot upload your own font, no own web domain; limited control of button style and no free-form landing pages for the link page. | IG | M |  |
| 298 | Webinars | No dedicated webinar page or format; no Google Meet link creation; Zoom needs a server switch. | IG | M |  |
| 301 | Lower prices by country | No lower prices by buyer country (purchasing-power pricing). | IG | M |  |

### B10: Ads: leads and results sent back to Meta (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 57 | List of every lead from each ad | Download leads by stage, and move a lead to the pipeline with a salesperson in one click | WA | M |  |
| 54 | Reply automatically to DMs that come from ads | Greeting buttons set on the ad itself | IG | M |  |
| 63 | Send sales and lead events back to Meta ads | Report purchases from Instagram chats to Meta | IG | M |  |
| 53 | Send results back to Meta (conversion tracking) | Find buying events in the chat text and send them to Meta | Both | M? |  |
| 60 | Website tracking pixel for ad conversions | Meta Pixel on your website and shop: set-up, code, check and events (pixel audiences are built) | Both | M |  |

### B11: Ads: creating and targeting (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 65 | Ad budget and schedule settings | A total budget for the whole run, and days and hours | WA | M |  |
| 56 | Create and publish Meta ads from the dashboard | Website ads aimed at sales | Both | M? |  |
| 62 | Connect ad accounts and pages | Several Meta business accounts in one workspace | WA | M? |  |
| 64 | Ad audience targeting | Targeting by behaviour, and AI targeting ideas | WA | M? |  |
| 61 | AI creates ads for you | AI video ads, ads from a product photo or web link, and saved written ads | WA | M |  |

### B12: Forms: smarter forms (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 184 | Show or hide form questions based on answers | Showing, hiding or skipping questions inside a form based on earlier answers. | WA | M |  |
| 181 | Forms with live data | A form cannot pull free slots, prices or stock from your system and show them while being filled. | WA | M |  |
| 179 | Automatic follow-up after a form is submitted | Open a support ticket from a form | WA | M |  |
| 189 | File download or redirect after form submit | No web form thank-you page, so no download or redirect after submitting. | IG | M |  |
| 190 | Protected forms | No access restriction on a form, and there are no Instagram forms. | IG | M |  |
| 192 | Score leads from form answers | No points or score worked out from form answers. | WA | M |  |

### B13: Google Sheets, API and AI assistants (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 274 | Google Sheets | No contact sync in either direction, no campaign sent from a sheet, no trigger when a row changes, and orders or chats are not saved unless you build a flow for it. | Both | M? |  |
| 275 | API to control the inbox and chatbots | Cannot assign chats, change chat status, manage staff, add notes, show typing, edit or delete messages, set agent availability, block users or handle comments. | Both | M |  |
| 280 | API for account health, balance and reports | No API for number health, credit balance, charges or pipeline numbers. | WA | M |  |
| 273 | Control the account from an AI assistant (MCP) | No assignment, template list, balance check, several accounts at once or ready AI skills. Setting it up is technical. | Both | M |  |
| 285 | Analytics and ad tracking tool connections | No Google Analytics 4 connection and no Meta Pixel on your store or website. | WA | M |  |

### B14: More app connections (4)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 291 | Slack connection | Slack alerts, replying and assigning from Slack. | WA | M |  |
| 295 | Save customer files to Google Drive | Copying customer documents to Google Drive and logging them in a sheet. | WA | M |  |
| 282 | Courier and returns app connections | Return Prime and Unicommerce. | WA | M |  |
| 289 | Loyalty program connections | Eber, Nector, Yuko reward and points messages. | WA | M |  |

### B15: WhatsApp number set-up and care (7)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 361 | Connect many WhatsApp numbers to one account | No adding many numbers at once with a result report. | WA | M |  |
| 362 | Move your number from another provider | Guided steps to move a number from another provider | WA | M |  |
| 363 | Edit WhatsApp business profile from the dashboard | No bulk edit across many numbers; the WhatsApp display name must be changed in Meta's own manager. | WA | M |  |
| 385 | Protect the number with a PIN | No screen to turn on or change the PIN later on its own; the manual form tells you to set it in Meta first. | WA | M? |  |
| 373 | Keep personal chats out of the business inbox | No way to keep personal chats out of the inbox or mark someone as internal staff. | Both | M | talk to the other system: shared files |
| 376 | Delete old chats automatically | A retention setting that deletes old chats automatically (there are no call recordings). | WA | M | You decide first; talk to the other system: shared files |
| 375 | Use two providers on the same number | Sharing a number with another tool is not offered, documented or tested; Connect with Facebook sets the number up for us only. Unsure it works in practice. | WA | M | You decide first |

### B16: Help, limits and apps (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 310 | Product guides and training inside the tool | No step-by-step feature walkthroughs or setup demo videos inside the tool. | Both | M |  |
| 366 | Product news, feedback and early access | No feature voting, public roadmap, early-access switch or bug report with screen recording. | Both | M |  |
| 367 | Spending limit and spend warnings | AI limit per team member, and choice of warning level | WA | M |  |
| 372 | Free public tools | Free tools: number-on-WhatsApp check, message without saving, ban risk checker. | Both | M |  |
| 383 | Your own web address (custom domain) | No custom domain for the dashboard. | WA | M |  |
| 377 | Desktop app for Windows and Mac | No Windows or Mac app to install. | Both | M | You decide first |

### B17: Company login and sign-in codes (2)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 360 | Single sign-on (company login) | No Microsoft login, no SAML, no way to force the whole team to use company login. | WA | M? |  |
| 371 | Sign in with Google or an emailed code | Sign in with an emailed code, WhatsApp code or Apple | Both | M? |  |

### B18: Billing: pause a plan, automatic top-up (2)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 364 | Download invoices and manage billing yourself | Pause a plan (billing-only role is wave 51) | Both | M? | You decide first |
| 369 | Automatic top-up of message credit | No message credit balance and no automatic top-up of messages or AI credits. | WA | M | You decide first |

### B19: Campaigns: choosing and testing (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 72 | Leave chosen people out of a campaign | No 'opted-in only' choice, no filter for inactive contacts or by country. | WA | S |  |
| 89 | Check recipients and test before sending a broadcast | No test send for Instagram broadcasts. | IG | S |  |
| 77 | Campaign calendar | No calendar or month view and no AI-suggested campaigns. | WA | S |  |
| 78 | Create and submit templates in the dashboard | Create templates through the public API, ready code samples, and copy templates in bulk to another number or workspace | WA | S |  |
| 76 | Ask customers to share phone number or location | Button that asks a customer for their phone number (also for username-only customers); location request from campaigns | WA | S |  |
| 82 | Picture, video, file and location headers on templates | No animated GIF header, no clickable title and no app deep-link button. | WA | S |  |

### B20: Campaigns: pacing and stopping (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 85 | Send large campaigns in paced batches | You cannot set timed batches or the gap between messages yourself. | WA | S |  |
| 86 | Stop follow-ups once the person replies or buys | Stopping on message read, link click or delivery failure. | WA | S |  |
| 90 | Broadcast a normal message to recently active people | No free-form WhatsApp broadcast to recently active people. | WA | S |  |
| 84 | Send campaigns from your own software (API campaigns) | The API cannot attach a different picture or file per send, schedule a send or return a cost estimate. | WA | S |  |
| 87 | Tracking tags and branded links | Your own branded domain for tracked links | WA | S |  |
| 88 | Back-in-stock, price-drop and wishlist alerts | No separate 'you still have this on your wishlist' reminder. Works for our built-in store. | WA | S |  |

### B21: Payments and orders (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 331 | Payments dashboard and status | No CSV export of payments and no API to look up a payment's status. | WA | S |  |
| 332 | Send a payment request from the chat | Itemised list and expiry date on a payment link | WA | S |  |
| 336 | Order status messages | No 'out for delivery' message, no cancelled message for orders from our own store, and no product photo in these messages. | WA | S |  |
| 337 | See and edit store orders beside the chat | Editing, cancelling and refunding open the separate order page; no duplicate-order button; orders held in Shopify or WooCommerce are not managed here. | WA | S | talk to the other system: shared files |
| 338 | Automatic checkout bot | No ready-made bot that takes a cart all the way through address and payment; you have to build it. | WA | S | talk to the other system: shared files |
| 342 | Questions and details asked at checkout | Up to 5 custom questions, not 10; fewer question types. | IG | S |  |

### B22: Bookings, prices and quotes (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 345 | Booking confirmations and reminders | Choose reminder times and wording | WA | S |  |
| 346 | Booking limits, fees and management | No cap on bookings per day and no part-payment deposit (only the full price). | WA | S |  |
| 354 | Send quotes and invoices in chat | The quote is not a document and prices are not locked; no button to send the invoice or receipt to the customer on WhatsApp. | WA | S |  |
| 350 | Pay-what-you-want and sale prices | No pay-what-you-want (buyer cannot choose the amount). | IG | S |  |
| 351 | Refund policy and refunded orders | Refund wording is not a pick-list of ready terms; a partial refund keeps download access. | IG | S |  |
| 349 | Order tracking widget on the store | No general 'report a problem' button. | WA | S |  |

### B23: Link page and digital products (9)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 299 | Changeable QR codes | No QR codes whose destination you can change later. | IG | S |  |
| 300 | Embeds and link previews | No rich preview cards of other websites, no video on the link page, and buttons accept web addresses only (no email or phone buttons). | IG | S |  |
| 302 | Media gallery | The link-in-bio page itself has no gallery or video; video is YouTube only (no uploading your own). | IG | S |  |
| 304 | Product pages and shop page | No per-product highlights or FAQs (only a shop-wide FAQ), no custom text on the buy button, no direct "send this product" step on Instagram (cards are typed by hand). | IG | S |  |
| 305 | Receipts, thank-you message and re-downloading purchases | No sign-in by email code; the email carries no file download link; no custom thank-you note (the wording is fixed); no re-download button in the account page. | IG | S |  |
| 306 | Reviews and sales count on product pages | No "Verified Buyer" badge; the seller can hide individual reviews; no "number sold" count shown to visitors. | IG | S |  |
| 307 | Search engine and sharing settings | No separate hand-written search title and description for the shop home or the link page. | IG | S |  |
| 308 | Several link pages | Cannot create more than one link page. | IG | S |  |
| 309 | Tip page | No tip page: supporters cannot pay a tip with suggested or any amount. (Staff can send a payment link for a fixed amount from chat, which is not a public tip page.) | IG | S |  |

### B24: Instagram: everyday tools (12)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 251 | Follow-up reminder if no click or reply | Switch in the flow builder to track link clicks | IG | S |  |
| 253 | Starter questions in a new chat | No per-language versions, no drag to reorder and no preview on this screen. | IG | S |  |
| 254 | Opening message with a button before the link | The opening message is text only (no picture-card version), no rotating opening wordings, and it is not skipped just because a chat is already open. | IG | S |  |
| 255 | Send voice or audio messages | On Instagram you cannot record a voice note in the browser and files are not converted to the right format for you. | IG | S |  |
| 256 | Always-visible menu in the DM | No separate menu per language. | IG | S |  |
| 257 | Delay before replying so it feels human | No random delay (for example 0 to 60 seconds); no typing pause before ordinary automation messages. | IG | S |  |
| 259 | Quick reply buttons | 11 options rather than 13; no forms on Instagram. | IG | S |  |
| 263 | DM queue when limits are hit | No screen or banner showing how many are waiting. | IG | S |  |
| 264 | Preview and test an automation before going live | No test code or QR code to try it from another account; no pane dedicated to testing a sample comment. A test username only works if that account has already been in contact. | IG | S |  |
| 265 | Block people or exclude them from automation | No "mark as spam" action and no excluding a whole group or folder of people in one setting. | IG | S |  |
| 266 | Like comments, story replies and DMs | Cannot like or unlike comments or posts, and nothing is liked automatically. | IG | S |  |
| 269 | Short link rotation | No rotating of short links between messages. Tracked links exist but each is simply our own redirect address. | IG | S |  |

### B25: Forms: answers and templates (7)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 180 | Form completion reports | No sent-versus-completed rate, drop-off or time-taken report, and no one-click retargeting of people who completed. | WA | S |  |
| 182 | View and export form answers | Date filter and Excel file for form answers | WA | S |  |
| 183 | Events and registrations | No waitlist and no dedicated one-off events with their own registration list. | Both | S |  |
| 186 | Alerts for new submissions and bad feedback | No built-in submission alert switch, no SMS notice, and no ready low-rating alert or follow-up (it has to be built as a flow). | WA | S |  |
| 187 | Collect a delivery address in chat | The in-chat address form is not pre-filled and does not offer saved addresses; India only. | WA | S |  |
| 188 | Email verification on forms | No emailed 6-digit code to prove the address is real and no 'verified' mark on answers. | IG | S |  |
| 191 | Ready-made form templates | Ready-made booking, loan, insurance, feedback or lead form templates and free builder tools. | WA | S |  |

### B26: Reports, ads and API extras (10)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 317 | AI agent performance report | No after-hours or language coverage, no leads generated, no text versus voice split. | WA | S |  |
| 320 | Set your own sales goals and conversion events | No money value on your own named goals, the attribution windows cannot be changed, and your own goals are counted only from flow steps, not automatically from bookings or orders. | WA | S |  |
| 323 | Estimate of money saved | No estimate of money saved by AI or free messages and no comparison with staff wages. | Both | S |  |
| 326 | Shareable public results report | No public link to show your results to brands. Reports can only be shared with members of your own team. | IG | S |  |
| 55 | Message people who fill a Facebook lead form | Copy each lead to Google Sheets | WA | S |  |
| 58 | Choose what counts as an ad conversion | Send a conversion on a tag, template, cart or keyword without a flow; retry button for failed events | WA | S |  |
| 67 | Custom greeting and quick questions for ad clickers | Separate tap-to-ask questions for each ad shown before the first message is sent. | WA | S |  |
| 279 | Send or fetch data with a web request step | Cannot paste a cURL command to fill the step. | IG | S | talk to the other system: shared files |
| 290 | Safety controls for AI assistant access | No preview of audience size and cost, no log of what the assistant did, and single messages are not confirmed first. Levels are set in a technical settings file, not on a screen. | WA | S |  |
| 293 | Export the list of team users | No download of the team user list as a file (the full workspace export does not include users). | WA | S |  |

### B27: Setup and support (7)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 365 | Price calculator | No calculator for monthly cost before buying. | Both | S |  |
| 370 | Number health and quality status page | No export of the list of numbers; business verification status is only covered by a green-tick checklist. | WA | S |  |
| 374 | Set account and personal time zones | The personal time zone applies to your notifications, not to every time shown. | Both | S |  |
| 378 | Guided getting-started checklist | No prompt for Android users to switch to a proper browser. | IG | S |  |
| 380 | Private expiring links for files | You cannot make a share link and choose how long it lasts (10 minutes to 7 days). | Both | S |  |
| 382 | Warnings and one-click reconnect when the connection breaks | No email alert when the connection breaks. | IG | S |  |
| 384 | Add India seller compliance details | India seller legal and grievance-contact details required by Meta. | WA | S |  |

### B28 to B51: Large features, one each (24)

| Batch and no. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| B28, 185 | Take orders through a form | A form cannot list products with prices, check stock or take payment. | WA | L |  |
| B29, 334 | Third-party checkout tool connections | GoKwik, Shopflo, Razorpay Magic, Cashfree, Shiprocket checkout, Breeze connections. | WA | L |  |
| B30, 276 | Marketing automation tool connections | CleverTap, MoEngage, WebEngage, Klaviyo and Kit (Mailchimp is built) | WA | L |  |
| B31, 277 | Help desk connections | No Zoho Desk, Freshdesk or HubSpot link. | WA | L |  |
| B32, 278 | Accounting and billing software connections | No Tally, Zoho Books, Swipe or Wafeq connection. | WA | L |  |
| B33, 355 | Subscriptions and recurring payments | Subscriptions and recurring payments for your customers | IG | L |  |
| B34, 357 | Product recommendations per customer | No recommendations worked out for each person and no automatic product messages picked for them. | WA | L |  |
| B35, 59 | Track chats from Google ads and report back to Google | No tracking of Google ad chats or reporting back to Google. | WA | L |  |
| B36, 359 | Prepaid message wallet with top-up | A prepaid message wallet, UPI or card top-up, recharge links. | WA | L | You decide first |
| B37, 379 | Help centre and contact form for your own customers | Help articles for your customers, a chat widget to show them in, and a contact form. | Both | L |  |
| B38, 283 | Other online store platform connections | Amazon SmartBiz, JoonWeb, OpenCart, VTEX. | WA | L |  |
| B39, 281 | Browser extension | Extension to start WhatsApp chats or save contacts from web pages, phone number detection, Zoho popup, LinkedIn save. | WA | L |  |
| B40, 287 | Embed the chat inside your own software | No embeddable inbox. | WA | L | talk to the other system: shared files |
| B41, 292 | Connect any other chat channel yourself | Cannot plug your own messaging channel into the inbox. | WA | L | talk to the other system: shared files |
| B42, 83 | RCS messages and ads | Picture cards, carousels and two-way RCS chats, after wave 44 adds basic RCS sending | WA | L |  |
| B43, 381 | Raise your sending limit by uploading business documents | Cannot upload GST or business documents to raise the limit. | WA | L | You decide first |
| B44, 288 | Industry software connections | Edmingle, TagMango, Zenoti, Investwell. | WA | L |  |
| B45, 368 | White-label and reseller portal | No white-label or reseller portal: no own logo, domain or prices, no managing client accounts, margins or shared wallet. | Both | L | You decide first |
| B46, 284 | Partner API and white-label | No partner API, client account management, SDK or white-label. | WA | L | You decide first |
| B47, 66 | Create Google ads from the dashboard | Creating Google search or Performance Max ads, AI keywords, pin code targeting, negative keywords, search volume ideas, budget suggestions. | WA | L |  |
| B48, 68 | Pay for ads from a prepaid wallet in the tool | Prepaid ad wallet, top-up in the tool, creating a Google ad account, AI creative charges. | WA | L | You decide first |
| B49, 296 | Courses | No online courses (no lessons or course area). Only single downloadable files can be sold. | IG | L |  |
| B50, 303 | Paid challenges | No paid challenges. | IG | L |  |
| B51, 286 | App marketplace with add-on integrations | App marketplace with add-ons from other developers | Both | L | You decide first |

## System B: open parts of the version plan

| No. | What is still open | State today | Size |
|---|---|---|---|
| VB1 | Number and connection alerts sent to the owner on WhatsApp | Today they come in the app, as a phone alert and by email | S |
| VB2 | Arabic, German, French and Chinese: the rest of the texts | About 18% is translated, the rest shows in English | L |
| VB3 | Hindi and 8 more Indian languages: the newer texts | About 1,550 texts in Hindi and 2,060 in each of the others show in English | M |
| VB4 | Delivery time limit for marketing templates | Works for utility and login code templates only | S |
| VB5 | Meta's automatic picture and text improvements in campaigns | Cannot be switched on | S |
| VB6 | Default follow-up on a template | Not there | S |
| VB7 | Template library with templates Meta has already approved | Each template still goes to Meta first | M |
| VB8 | Chat panel inside HubSpot, Zoho or Salesforce | CRM details beside our chat and a link are built. Each CRM needs its own marketplace app | L |
| VB9 | monday.com connection | Not there | M |
| VB10 | AI agent through the public API | Not there | M |
| VB11 | Comment on an ad: choose one ad from a list, boosted ads, comments on Facebook ads | Works for "any of my ads" only. Same area as backlog 143, agree with System C | M |
| VB12 | Instagram posts: collaborators and location | Create, publish and schedule are built. Product tags are backlog 358 | M |
| VB13 | Instagram post calendar: AI captions, drag and drop, week view | Left out of wave 55 | S |
| VB14 | Best time to post | Left out of waves 26 and 55 | S |
| VB15 | Link page: revenue that came from the page | Clicks and history are built | S |
| VB16 | Web forms: warning when a visitor closes a half-filled form | Saving and the reminder are built | S |
| VB17 | WhatsApp Pay with PayU, BillDesk or Zaakpay | Razorpay only. No way to refund with the others | M |
| VB18 | Pay requests on WhatsApp outside the 24-hour window | Meta's template rules must be confirmed first | S |
| VB19 | Import past Shopify orders | Shopify must approve it first | M |
| VB20 | SMS campaigns: A/B tests and click tracking | Left out of wave 41 | M |
| VB21 | Backup message for chat replies, sequences, API messages and booking reminders | Works for campaigns, flows, store events and order messages | M |
| VB22 | Bodhinox sells SMS credits | Needs a wallet. You decide first | L |
| VB23 | Permissions per contact or per field | Left out of wave 50 | L |

## System B: small open jobs

Found in earlier waves, not checked again.

- A pay-now offer stopped by our own checks is listed as unclear although it was not sent (wave 34)
- The campaign list has no translated text when the cost cap stops a campaign (wave 34)
- The Booking apps card has no edit button (wave 38)
- "Retry failed" above 1,000 people can leave a campaign in sending; Resume clears it (wave 47)
- After an hour of throttling, waiting people need Resume (wave 47)

## System C: finish first

The 15 open pull requests of System C (255, 272, 290, 293, 294, 302, 303, 305 to 308, 318, 320, 322, 324). System A prepares them on `a/sync/other-c`; the owner merges them.

## System C: backlog features (123)

### A06: Flows: managing them, and entry links (1)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 128 | Flow actions on contacts and chats | A flow cannot delete the contact. Only two chat statuses (open, resolved) can be set. | IG | S | Moved to batch A11: it needs the new chat status first |

### A08: Contacts: groups, sources and consent (8)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 154 | Segments and audience filters | Filter by the automation that brought the person, or by their comments | IG | S |  |
| 156 | Automatic tags showing where a contact came from | No automatic source tags (first message, QR scan, web page, API, broadcast) and no automatic tag per import batch. | Both | S |  |
| 164 | Lead qualification and scoring by bot or AI | A list of only hot or AI-captured leads that you can sort, filter and export by score. | WA | S |  |
| 165 | One customer profile across channels | Not matched or merged automatically when the phone number is the same; email is not a chat channel. | Both | S |  |
| 166 | Opt-in and opt-out by keyword or button | Opt-out report (own keywords and confirmations are built) | WA | S |  |
| 167 | Ready-made smart audiences | One-tap groups: active, inactive, at risk (best-customer groups are built) | Both | S |  |
| 173 | Consent, opt-out and personal data requests | A consent tick collected in a WhatsApp form is not automatically saved as marketing consent. | Both | S |  |
| 178 | Update contact details from incoming data | Save columns of a campaign file to the contact | Both | S |  |

### A09: AI: how it speaks and when it stops (8)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 16 | Make automatic replies feel human | Break a long reply into up to 3 short messages, and a delay setting | WA | S |  |
| 26 | Set the AI name, greeting, tone and reply length | No reply-length setting (short, medium, long); the greeting is a suggestion the AI may use, not a fixed first message; the starter is a template, not AI-written. | WA | S |  |
| 49 | Choose AI name, tone, reply length and emojis | No separate reply-length or emoji control and no optional 'written by AI' note. | IG | S |  |
| 30 | AI closes finished chats by itself | The AI asks if the question is solved, reminds once if silent, then closes the chat | WA | S |  |
| 33 | AI marks which messages still need an answer | AI does not decide whether a reply is really needed (a thank-you still counts); no WhatsApp groups. | WA | S |  |
| 39 | Limit what the AI may talk about or say | Tick-list of allowed topics (today you write the limits as instructions) | IG | S |  |
| 38 | Hand a chat to the AI agent by rule or by staff | The simple comment-reply rules only send fixed text; routing to AI needs a flow. | IG | S |  |
| 25 | Ready-made AI agent templates | No ready receptionist, returns, admissions, KYC or hiring agents. | WA | S |  |

### A10: AI: small helpers (8)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 7 | AI starts automations by meaning instead of keywords | Meaning matching does not work on comment triggers (words only), and a flow cannot branch on a plain-language condition. | IG | S |  |
| 23 | AI writes public replies to comments | Replies do not use your knowledge base. | IG | S | talk to the other system: shared files |
| 28 | Use your own AI provider key | Use your own Gemini key (today Gemini runs on the platform key) | IG | S |  |
| 37 | AI writes the FAQ list from your website | The AI does not write a list of questions and answers for you. | Both | S |  |
| 42 | AI asks for feedback after a purchase | It is a fixed automatic message, not the AI agent asking; the AI has no feedback skill for other purchases. | WA | S |  |
| 43 | AI builds an audience filter from a sentence | Not offered for Instagram broadcasts. | IG | S | talk to the other system: shared files |
| 47 | AI sets reminders from plain words | Typing something like 'call at 6:30' and having a reminder created automatically. | WA | S |  |
| 50 | History of what the AI replied | Cost per reply is shown as tokens, not as AI credits. | IG | S |  |

### A11: Inbox: status, helpers and reply times (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 194 | Open, closed and resolved chat status | A "Pending" chat status | Both | M |  |
| 211 | Add helpers to a chat without handing it over | No way to add named helpers or collaborators to a chat. | Both | M |  |
| 199 | Mention a teammate in a note | No separate mentions view, a mention does not give access to a chat the person cannot see, and no comment on one message or files in notes. | Both | M |  |
| 230 | Reply-time targets with alerts and escalation | List of late replies, several escalation levels, alerts for priority messages, overdue banner | Both | M |  |
| 245 | Share chosen messages with someone outside by web link | Turning chosen messages into a shareable web page, deleting it, and view history. | WA | M |  |
| 248 | Tell automated messages apart from human ones | Shows names rather than the agent's photo. | IG | M? |  |

### A12: Inbox: staff, brands and privacy (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 212 | Hide sensitive information in messages | No masking or blocking of card, Aadhaar or PAN numbers in chats and no blur on images. | Both | M | You decide first |
| 208 | Several WhatsApp numbers in one inbox | Staff cannot each connect their own number; an admin connects numbers and chooses who can use them. | WA | M |  |
| 193 | Manage staff accounts | No suspend or restore, no CSV bulk add or bulk delete, no resend (you make a new link), no phone code, no hand-over of a leaver's contacts. | Both | M |  |
| 239 | Extra details and reporting lines for team members | No branch or employee ID fields, no custom staff fields, no who-reports-to-whom. | Both | M |  |
| 240 | Group channels and saved replies by brand | No brands: numbers are not grouped by brand in the sidebar and saved replies cannot be split or reordered by brand. | Both | M |  |
| 247 | Team chat between staff | No general staff chat or direct messages between colleagues, and cannot attach customer messages or tickets to them. | Both | M |  |

### A13: Inbox: richer messages (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 217 | Saved replies with buttons, menus, polls or forms | No polls. A form cannot be stored as a saved reply. | WA | M |  |
| 221 | Type a normal message after the 24-hour window has closed | A typed message is not wrapped in a template and delivered after the window closes. | WA | M |  |
| 228 | Reactions, quoted replies, typing and read receipts | Read status for Instagram, and typing sign while staff type | IG | M |  |
| 243 | Send and receive photos, video, voice, files and stickers | Cannot send stickers or GIFs, the only file type that can be sent is PDF, and large or unsupported items are not turned into a link. | IG | M |  |
| 250 | See where others tag or mention you | No list of tagged posts, no notice of @mentions in comments or captions, no public reply to them. | IG | M |  |

### A14: Contacts: import, merge, files and history (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 148 | Contacts, custom fields, import and export | No Excel files or paste from a spreadsheet; no multi-choice fields; no per-role hiding of fields; owner cannot be set during import; export is a download only (not emailed), up to 50,000 rows. | Both | M |  |
| 153 | Import contacts from the phone address book | Import from a phone address book or VCF file (phone-app numbers already bring their contacts) | WA | M |  |
| 157 | Find and merge duplicate contacts | Cannot choose field by field which value wins; no automatic merge when a number becomes known. | Both | M |  |
| 162 | Files stored on a contact | Cannot upload or keep documents on the contact’s record. | Both | M |  |
| 151 | Contact history timeline | Show campaigns, automations, chat owners and tasks in the contact history | Both | M |  |
| 171 | Bring in past chats and contacts | Bring in old Instagram chats and contacts (WhatsApp phone-app history is built) | IG | M |  |

### A15: Contacts: behaviour groups and opt-ins (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 159 | Segments based on customer behaviour | Segments by last active date, device, website visits, and Shopify or WooCommerce purchases | WA | M |  |
| 177 | Segments based on dates | No yearly segments (birthdays, anniversaries) and no segment on the gap between two dates. | Both | M |  |
| 160 | Collect opt-ins on your store or with a link | Opt-in box for the Shopify checkout, and Meta opt-in link (pop-ups are built) | WA | M | talk to the other system: shared files |
| 161 | Control who can see each contact list | No private lists or per-person access to a list. | Both | M |  |
| 174 | Find and check contact email addresses | No email lookup and no check of whether an address will deliver. | Both | M | You decide first |

### A16: Flows: new triggers and actions (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 125 | Start a flow on chat events | Triggers for chat closed or reopened, closed with bad mood, a team member sending, message delivered, read or failed, reactions, edits, deletes and new groups. | WA | M |  |
| 114 | Add tags and update contact or order records from a flow | Cannot edit order records or separate company records, cannot look up a contact by ID, and no flow-based lead scoring (cannot add points to a contact). | WA | M |  |
| 119 | Automation actions for the team: notes, alerts, email, tasks and message clean-up | No internal note or @mention step, no send-email step, no create or complete task step, no forwarding or deleting messages. | WA | M |  |
| 132 | Run automations on a schedule | Pick people by how long they have been quiet, and run over deals or orders | WA | M |  |
| 137 | Start a flow from an email, link click or meeting booking | Start a flow from an email or a link click (bookings are built) | WA | M |  |
| 133 | Track flow results and download answers | Money value on a logged goal, ending the flow when a goal is reached, and downloading the answers a bot collected. | WA | M |  |

### A17: Flows: templates, reuse and languages (8)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 113 | Ready-made chatbot and automation templates | Making and saving your own templates, packaging flows to share or sell to clients, and a new-follower template. | Both | M |  |
| 122 | Link flows together and jump between steps | Returning to the first flow after a sub-flow finishes, and a loop step with a set number of repeats. | WA | M |  |
| 124 | Reusable blocks, variables and saved replies across flows | No saved groups of steps to drop into a flow, saved replies cannot be reused inside flows. | WA | M |  |
| 134 | AI writes and times follow-ups | The AI writes and times follow-ups from the chat | WA | M |  |
| 142 | Bot replies in the customer's own language | Flow messages cannot be written in several languages and picked per customer; contacts have no language field. | WA | M |  |
| 147 | Link buttons and card carousels without a template | Link button in WhatsApp flow steps (the card carousel is built) | WA | M |  |
| 144 | Follow a lead from Instagram on to WhatsApp | No automatic follow-up sent on WhatsApp after capture on Instagram. | Both | M? | talk to the other system: shared files |
| 99 | Move Instagram leads to WhatsApp | If the number already belongs to another contact it is not saved or merged automatically. | Both | M? | talk to the other system: shared files |

### A18: AI: better knowledge (5)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 2 | AI answers common questions | Cannot send images or files in its answers. | IG | M |  |
| 5 | Your own fixed question-and-answer pairs | Attachments on exact answers, and import or export of many answers at once | WA | M |  |
| 9 | Find and fix gaps in the AI knowledge base | No weekly suggestions from good and bad chats, no duplicate or outdated detection, no AI-drafted tidy-up, no editable wiki with version history. | WA | M |  |
| 18 | AI learns from your past chats | No import of old chats, cannot add a chosen message to knowledge, no automatically drafted FAQs, no learning from best-rated chats. | WA | M |  |
| 51 | Show help articles inside a chat | No help-centre articles for your customers, and no way to pick an article and drop it into a chat. | WA | M |  |

### A19: AI: understands more (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 3 | AI remembers each customer and the conversation | No long-term memory of past chats, nothing shared across channels, no memory templates; history length is not shown as a setting. | Both | M |  |
| 4 | AI scores customer mood and satisfaction | A mood or satisfaction score per chat, reasons, a mood filter and an alert when it drops. | WA | M |  |
| 13 | AI reads photos, files and form answers customers send | AI cannot read photos, receipts or PDFs, has no per-photo charge, and sends no polite 'I cannot read that' reply. | WA | M |  |
| 19 | AI reviews chats for topics, problems and spam | Report of topics customers ask about, a quality score per chat, weekly coaching for agents, flags for angry customers and competitor mentions | WA | M |  |
| 20 | AI searches the internet while replying | Live web search while replying (WhatsApp and Instagram) | WA | M | You decide first |
| 8 | Ask questions about your own data and get reports | Cannot type your own question and get an answer, table or chart. | WA | M | talk to the other system: shared files |

### A20: AI: control and testing (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 10 | Set rules and procedures the AI must follow | No separate blocked-topic list, no maximum discount with manager approval, no step-by-step playbooks per situation. | WA | M |  |
| 17 | Test the AI before going live | Test on your own Instagram with a code, and saved test cases | IG | M |  |
| 24 | Manage AI agent versions and copies | No draft versus published versions, no version history or restore, no export/import to a file or copy to another channel with training. | WA | M |  |
| 27 | Several AI agents with different jobs that pass chats between them | No routing to a particular AI agent by what the customer wants, and AI agents do not pass chats to each other. | WA | M |  |
| 48 | AI skills you switch on or describe yourself | No on/off skill library such as 'book' or 'qualify leads' (lead capture goals are Instagram only), and the one-sentence fill is a simple template rather than a skill drafted by AI. | WA | M |  |
| 52 | Take over from or hand back to Meta's built-in AI agent | Handover trigger when Meta's AI passes a chat to your team or takes it back. | WA | M | talk to the other system: shared files |

### A21: AI: sets up and writes (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 14 | AI sets up your AI agent for you | AI writing the agent's role, instructions and business profile from your website or description, follow-up questions and a plan to approve. | WA | M |  |
| 15 | AI suggests wording for replies and DMs | No AI help inside the flow builder to write several public reply ideas or DM variations, or to change tone, length or language of a message. | IG | M |  |
| 22 | AI sets itself up from your past posts and chats | Learning your voice from your Instagram bio, comments, past posts and inbox, and drafting tone and sample replies. | IG | M |  |
| 35 | AI rewrites rejected templates and resubmits them | The AI rewrites a rejected template and sends it to Meta again by itself | WA | M | talk to the other system: shared files |
| 36 | AI suggests which campaigns to run next | The AI does not propose campaign ideas on its own from customer questions, your website, holidays or similar brands. | WA | M | talk to the other system: shared files |
| 44 | AI fills in extra information for each contact | AI does not research or generate a value for each contact (no industry, size or AI column in the contact list). | WA | M |  |

### A22: AI for sales and returns, and channel extras (6)

| No. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| 21 | AI sells and recommends products in DMs | No reading of customer mood, and no ready checkout link created in the chat. | IG | M | talk to the other system: shared files |
| 31 | AI handles return requests and checks who owns an order | The AI does not check a return against your policy to decide whether it is allowed. | WA | M | talk to the other system: shared files |
| 45 | AI opens support tickets from plain-word rules | The AI opens a support ticket from rules written in plain words (tickets themselves are built) | WA | M |  |
| 101 | Work alongside other apps connected to the same account | No way to choose which app handles a conversation or take it back, and no warning that another app is blocking replies. | IG | M |  |
| 108 | Send a call button or tap-to-call link | Tap-to-call link for websites, and a call button in normal chat messages | WA | M |  |
| 110 | Web and app push notifications | No push notifications to website or app visitors. | WA | M |  |

### A23 to A51: Large features, one each (27)

| Batch and no. | Feature | What is missing | Channel | Size | Note |
|---|---|---|---|---|---|
| A23, 6 | AI books, moves and cancels appointments | The AI itself books, moves and cancels in the chat (today it gives free times and a link) | Both | L |  |
| A24, 1 | AI agent trained on your website and files | Excel uploads, live Google Sheets, separate knowledge per agent, automatic re-reading of the website, choosing pages, reading Notion or Confluence | Both | L |  |
| A25, 29 | AI asks before changing data or taking money | AI actions that ask the customer to confirm first, a sensitivity setting and a list of AI actions in the chat. | WA | L |  |
| A26, 98 | Choose who rings on an incoming call | Choose who rings: round robin, everyone, the owner, or a team | WA | L |  |
| A27, 103 | Handle missed calls with an automatic message or call-back | Voicemail and a "call me back" request (missed-call message is built) | WA | L |  |
| A28, 104 | Searchable call recording library with export and auto-delete | One searchable list of recordings with export; AI call notes with next steps and mood (recording and transcripts are built) | WA | L |  |
| A29, 117 | Start a flow from a phone or WhatsApp call | Start a flow from an incoming, ended or missed WhatsApp call, or call a customer from a flow | WA | L | WhatsApp calls only; the calling agent part is next version |
| A30, 138 | Start a flow when CRM records, tickets or tasks change | Start a flow when a CRM record, ticket or task changes | WA | L |  |
| A31, 131 | Ready app connectors inside flows | Ready blocks for HubSpot, Zoho, Salesforce and Zoom, a Shopify order lookup block, and loops over lists. | WA | L |  |
| A32, 129 | One flow that uses several channels | One automation cannot mix WhatsApp, SMS, email, RCS, push or voice, or have different wording per channel. | WA | L |  |
| A33, 143 | Chatbots and comment automation for Facebook Messenger and TikTok | Automatic replies to Facebook Page comments (Messenger itself is waves 43 and 44) | Both | L |  |
| A34, 158 | Own record types such as companies, orders or appointments | No company records and no custom record types you define yourself. | Both | L |  |
| A35, 168 | Separate segments and fields per WhatsApp number | No separate field values or segments per WhatsApp number, no dependent dropdowns, no filter by number. | WA | L |  |
| A36, 169 | Two-way shop customer and segment sync | No import of past shop customers, no shop segments, and no sync of tags, consent or segments back to the shop. | WA | L | talk to the other system: shared files |
| A37, 97 | Move a website visitor onto WhatsApp or SMS | Write to a website visitor later, after they leave | WA | L |  |
| A38, 46 | AI replies with voice, images or video | Spoken voice-note replies, voice-to-voice, and AI-made images or video in chat. | WA | L | You decide first |
| A39, 40 | Scheduled AI assistants that watch your account and suggest actions | No scheduled AI assistants that watch the account, prepare actions for approval, send a daily briefing, check campaigns, clean segments or suggest cost savings. | WA | L |  |
| A40, 11 | AI helper that operates the dashboard for you | No in-app assistant that carries out tasks on approval: finding contacts, bulk assign/tag/reply, ads, flagging unused flows, file import, voice commands, chat history, Hindi or Tamil. | WA | L |  |
| A41, 12 | AI predicts and flags who is likely to buy or leave | No churn risk, lifetime value, likelihood to respond, earning groups or demand spikes. | WA | L |  |
| A42, 34 | AI picks the best channel, wording and send time for each person | Choosing the best channel, wording and send time for each individual person. | WA | L |  |
| A43, 96 | Email in the same inbox | No email inbox, Gmail or Outlook connection. | WA | L | You decide first |
| A44, 223 | WhatsApp group chats in the team inbox | WhatsApp groups: read and reply in the inbox, create, members, invite links, campaigns, owner, tags, API and reports | WA | L | You decide first |
| A45, 32 | AI helps create and review your content | No post ideas, hooks, video scripts, post review or competitor analysis. | IG | L |  |
| A46, 41 | Voice, video avatar and highlight-to-ask AI on your website | Voice chat with AI on your website, talking video avatar, highlight-text-to-ask, joining meetings. | WA | L | You decide first |
| A49, 109 | Telegram, LINE, Viber and WeChat chats | No Telegram, LINE, Viber or WeChat chats. | Both | L | You decide first |
| A50, 105 | Truecaller business messaging | Truecaller messaging, campaigns and smart cards. | WA | L | You decide first |
| A51, 102 | Creator profile and tools for brand collaborations | No creator profile or marketplace for brand collaborations. | IG | L | You decide first |

## System C: open parts of the version plan

| No. | What is still open | State today | Size |
|---|---|---|---|
| VC1 | The AI creates new records in the CRM | It reads the CRM and updates fields with approval | M |
| VC2 | Automatic translation of staff replies | Incoming messages are translated. Staff press Translate for their own | S |
| VC3 | The AI changes the live Shopify cart | It sends a filled cart link. Needs a Shopify app with more rights | M |
| VC4 | Messenger: campaigns, sequences, payment, shop and booking steps, menu, AI photos and cards | Inbox, flows, AI answers and away replies are built | L |
| VC5 | SMS replies from customers, long numbers, SMS outside India, second SMS provider | Left out of wave 40 | L |
| VC6 | RCS messages, also as a backup (backlog 83) | Waits: you sign a provider first and one brand is verified in India | M |

## System C: small open jobs

Found in earlier waves, not checked again.

- A very late away reply can make a new message count as answered (wave 45)
- The deal tasks browser test failed once and passed on retry (wave 45)
- Optional AI check for WhatsApp spam
- Show what Khaga Support costs in AI usage

## Next version, not now

The owner, 31 December 2026: the AI Calling Agent and the phone apps are for the next version.

- AI Calling Agent (CA-0 to CA-8, System D)
- Android and iPhone app, and the app part of managing automations on the phone
- Backlog 106: Buy an Indian business number inside the product
- Backlog 111: Connect WhatsApp calls to an office phone system
- Backlog 311: Type messages offline and send later
- Backlog 294: Mobile app software kit and push notifications

## Waiting for the owner

- Server work: test copy of the system, second copy of web and worker, move to Singapore. The guide exists; no record that it was done

## Not planned: dropped or not possible

- DaySchedule bookings, sub-stages in pipelines, API keys per project, free public template maker, login codes without a tap, a free test number
- Backup message after "not delivered in N minutes": the customer could get it twice
- TikTok chats and ads (banned in India)
- Deleting a published Instagram post (Meta allows it only with another kind of login)
