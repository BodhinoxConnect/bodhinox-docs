# Backlog for System B, Bravo

**Areas:** campaigns, selling and payments, Instagram, ads, forms, reports, integrations, link page, setup and billing

**Status:** planned on 26 December 2026. All batches are started (owner, 26 December 2026), one after the other; nothing is merged until the owner says so. Read [README.md](README.md) first: it holds the split, the order and the rules.

Order: medium features first (B01 to B18), as the owner asked, then small, then large.

## Batches

| Batch | What | Features | Status |
|---|---|---|---|
| B01 | Payment and order follow-up | 5 medium | Built 26 December 2026, not merged: pull request 309, see [B01.md](B01.md) |
| B02 | Shop connection and catalogue messages | 5 medium | Being built, see [B02.md](B02.md) |
| B03 | Bookings and other selling | 6 medium | Designed: 330 is built next, the other five are off or wait, see [B03.md](B03.md) |
| B04 | Campaigns: sending control | 6 medium | Design: [B04](B04.md). 95, 79, 71 and 92 are ready to merge (330, 334, 335, 342); 74 (several numbers) is being built, then 81 |
| B05 | Campaigns: more message types | 7 medium | Designed: [B05](B05.md), not built. To build: 70, 73, 69. Not possible: 93. Owner decides: 94, 80, 91 |
| B06 | Reports: team, customers and spend | 6 medium | Designed: [B06](B06.md) |
| B07 | Reports: clicks, bots and posts | 7 medium | Designed, step 1 ready to merge (pull request 345), step 2 (316) ready to merge (pull request 347), step 3 (314) ready to merge (pull request 350), step 4 (313 a) ready to merge (pull request 354), step 5 (327 b) being built |
| B08 | Instagram: triggers and account safety | 6 medium | Not started |
| B09 | Instagram: richer messages, and link page | 7 medium | Not started |
| B10 | Ads: leads and results sent back to Meta | 5 medium | Not started |
| B11 | Ads: creating and targeting | 5 medium | Not started |
| B12 | Forms: smarter forms | 6 medium | Not started |
| B13 | Google Sheets, API and AI assistants | 5 medium | Not started |
| B14 | More app connections | 4 medium | Not started |
| B15 | WhatsApp number set-up and care | 7 medium | Not started |
| B16 | Help, limits and apps | 7 medium | Not started |
| B17 | Company login and sign-in codes | 2 medium | Not started |
| B18 | Billing: pause a plan, automatic top-up | 2 medium | Not started |
| B19 | Campaigns: choosing and testing | 6 small | Not started |
| B20 | Campaigns: pacing and stopping | 6 small | Not started |
| B21 | Payments and orders | 6 small | Not started |
| B22 | Bookings, prices and quotes | 6 small | Not started |
| B23 | Link page and digital products | 9 small | Not started |
| B24 | Instagram: everyday tools | 12 small | Not started |
| B25 | Forms: answers and templates | 7 small | Not started |
| B26 | Reports, ads and API extras | 10 small | Not started |
| B27 | Setup and support | 7 small | Not started |
| B28 to B52 | Large features, one batch each | 25 large | Not started |

## Medium features (start here)

### B01: Payment and order follow-up

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 347 | Follow up people who did not pay | Cannot list who in a campaign paid or did not, or send a follow-up to those with pending or failed payments. | WA | - |
| 348 | Messages triggered by payment gateway events | Refunds, failed payments, subscriptions and invoice events from the gateway cannot start messages or campaigns. | WA | shared files |
| 341 | Discount codes in messages | One-time discount codes in any message (cart series has them) | WA | - |
| 339 | Follow-up flows after purchase | Order events (paid, shipped, delivered) only start WhatsApp flows, and purchases by an Instagram contact are only known when paid through a link sent in that chat. | IG | shared files |
| 352 | Remind people who did not finish paying | Not on Instagram; no Hotmart or similar course-payment platform. | IG | - |

### B02: Shop connection and catalogue messages

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 329 | Shopify connection | Ready-made Shopify flows, and cancelling duplicate orders | Both | - |
| 333 | Sync store products to the catalogue | The Shopify or WooCommerce import is run by hand; it does not keep updating by itself. | WA | - |
| 75 | Product templates from the catalogue | Catalogue templates (single product, multi-product, full catalogue) and product broadcasts outside the window. | WA | shared files |
| 335 | Collect product reviews and feedback | The delay cannot be changed, no connection to review apps, and no import of reviews from Shopify. | WA | - |
| 340 | Chat cart finishes on the Shopify checkout | A WhatsApp cart is not turned into a filled Shopify checkout. | WA | - |

### B03: Bookings and other selling

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 330 | Bookings | Google Meet links, a daily booking limit, and times in the visitor's time zone (Google Calendar is built) | Both | - |
| 344 | Web pages that open inside WhatsApp (webviews) | No setting to open your own web page inside WhatsApp. | WA | shared files |
| 353 | Sell paid community access | Cannot sell paid access to a Telegram or Discord group. | IG | owner decides first |
| 356 | Third-party catalogue app sharing | No connection to an outside catalogue app such as QuickSell and no handling of catalogue access requests. | WA | - |
| 343 | Seller payouts to bank with statements | No payouts, bank statements, KYC checks, payout emails or fee and tax breakdown inside our product; those live in Razorpay. | IG | owner decides first |
| 358 | Tag shop products in posts and reels | Cannot tag shop products in posts or reels (the product does not publish Instagram posts). | IG | after wave 54 |

### B04: Campaigns: sending control

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 79 | Daily sending limit shown and respected | Your own lower daily limit, and automatic pause and resume the next day | WA | - |
| 95 | Set a maximum price or budget for a campaign | A maximum price per message (the campaign budget cap is built) | WA | - |
| 74 | Choose or spread sending across several numbers | Cannot split a campaign across numbers, use each contact’s assigned number, or set a backup number. | WA | - |
| 81 | High-speed bulk sending | Messages go out one after another; no speed tiers, paid speed boost or guaranteed high rate. | WA | owner decides first |
| 92 | Send at each person's local or best time | Sending at each person's local time or best hour. | WA | - |
| 71 | Decide what happens when someone replies to a campaign | Set per template, not per campaign; no campaign screen to choose who handles replies, and no option to keep sent chats down the inbox until the person replies. | WA | shared files |

### B05: Campaigns: more message types

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 70 | Template approval status, quality and history | No appeal or unpause button, no fix advice and no view of messages Meta is holding. | WA | - |
| 73 | Birthday and date-based messages | Cannot start a set number of days before the date (a delay step can only add time after it starts). | Both | shared files |
| 69 | Broadcast messages on Instagram | Plain text only (no images or buttons), cannot reuse a flow, send now only, and no starter DM to grow the list. | IG | - |
| 93 | Send polls | No WhatsApp polls, in campaigns or through the API. | WA | - |
| 94 | Send utility and OTP messages without creating a template | No Direct Send without a template. | WA | - |
| 80 | Email sending from the same tool | Send from your own email domain, drag-and-drop email builder, open, delivery and bounce reports, general email automation | Both | check with wave 42; owner decides first |
| 91 | Points, leaderboards and refer-a-friend rewards | No points for engaging on Instagram, no public leaderboard, no fake-account filtering. | IG | owner decides first |

### B06: Reports: team, customers and spend

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 322 | Customer satisfaction survey and score | Survey sent when a chat is closed, satisfaction score and report | Both | shared files |
| 318 | Chat volume and inbox reports | No after-hours count, no report of chats closed without an answer, no count of automatic messages by type, no inside/outside free-window split, no report table with bulk actions. | Both | shared files |
| 315 | Agent performance reports | No availability history report and no breakdown of each person’s activity per WhatsApp number. | Both | - |
| 319 | Sales pipeline and salesperson reports | No revenue per salesperson, no funnel with time between stages, no download. | Both | - |
| 312 | Campaign and team reports | No results per A/B version or step, no who-paused history, no reactions or opt-outs per campaign, and no report of messages sent outside campaigns grouped by tag. | Both | - |
| 321 | WhatsApp message spend report | No overall WhatsApp spend report by number, country and category, no Meta billed amounts, no monthly breakdown, credit history of debits and top-ups, or export. | WA | - |

### B07: Reports: clicks, bots and posts

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 313 | Click tracking | No per-button breakdown with names on the campaign page, no checkout-link source, device, location or page-load tracking. | Both | - |
| 316 | Chatbot reports with drop-off points | Comparing versions side by side, a goal step report and exporting the data. | WA | shared files |
| 327 | Template performance report | No blocked count or cost per template, no side-by-side template comparison, no benchmarks against other businesses, no breakdown of where sends came from. | WA | - |
| 324 | Build your own funnel reports | You cannot chain your own steps into a funnel or open the chats behind a figure. | WA | - |
| 325 | Results for each post, reel and story | No views, saves, shares or story link taps from Instagram, and no filters for reels or stories. | IG | - |
| 328 | Hashtag monitoring | No hashtag search or monitoring. | IG | shared files |
| 314 | Ad reports and sales per ad | No cost per qualified lead as its own figure and no search-terms report. | Both | - |

### B08: Instagram: triggers and account safety

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 270 | Comment on a post or reel sends a DM | Add a post by pasting its link; queue several "next post" automations (old comments are built) | IG | check with waves 52 and 53; shared files |
| 271 | Story reply or reaction sends a DM | No "next story" option; cannot limit to a chosen emoji (reactions are all on or all off); nothing for question stickers or a separate automation per link sticker; story IDs are typed by hand (no picker); behaviour on Highlights not confirmed. | IG | check with waves 52 and 53; shared files |
| 272 | Comments during a Live send a DM | No public reply on a Live comment (DM only). Not yet confirmed on a live Instagram account. | IG | shared files |
| 262 | Automatic slow-down to protect the account | No spacing messages out to look less like spam, no special handling for viral spikes and no automatic pausing of automations when the account is limited. | IG | - |
| 267 | Warnings when Instagram limits you or an automation fails | No warning that Instagram is restricting messages or blocking public replies, nothing about blank messages or when sending will resume, and no email when an automation stops or errors. | IG | - |
| 268 | Log of each comment and why it was skipped | No single list of every comment showing whether the reply and DM went out and why a comment was skipped. | IG | shared files |

### B09: Instagram: richer messages, and link page

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 252 | Send pictures, video, PDF, cards and carousels | Cannot send several pictures in one go, the saved library does not hold PDFs or voice notes, and cannot share one of your own posts. | IG | - |
| 260 | Links open straight in the shopping or video app | Links in DMs are not made to open directly in the Amazon, YouTube or other app. | IG | - |
| 261 | Product cards with name, price and link in DMs | Name, picture and price are typed by hand; they are not pulled from your product list. | IG | shared files |
| 258 | Giveaway and contest entry flow | The ready template stops at "you are entered": the reward step is for you to add. No automatic winner picking. | IG | shared files |
| 297 | Customise page design and address | No video backgrounds, cannot upload your own font, no own web domain; limited control of button style and no free-form landing pages for the link page. | IG | - |
| 298 | Webinars | No dedicated webinar page or format; no Google Meet link creation; Zoom needs a server switch. | IG | - |
| 301 | Lower prices by country | No lower prices by buyer country (purchasing-power pricing). | IG | - |

### B10: Ads: leads and results sent back to Meta

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 57 | List of every lead from each ad | Download leads by stage, and move a lead to the pipeline with a salesperson in one click | WA | - |
| 54 | Reply automatically to DMs that come from ads | Greeting buttons set on the ad itself | IG | - |
| 63 | Send sales and lead events back to Meta ads | Report purchases from Instagram chats to Meta | IG | - |
| 53 | Send results back to Meta (conversion tracking) | Find buying events in the chat text and send them to Meta | Both | - |
| 60 | Website tracking pixel for ad conversions | Meta Pixel on your website and shop: set-up, code, check and events (pixel audiences are built) | Both | - |

### B11: Ads: creating and targeting

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 65 | Ad budget and schedule settings | A total budget for the whole run, and days and hours | WA | - |
| 56 | Create and publish Meta ads from the dashboard | Website ads aimed at sales | Both | - |
| 62 | Connect ad accounts and pages | Several Meta business accounts in one workspace | WA | - |
| 64 | Ad audience targeting | Targeting by behaviour, and AI targeting ideas | WA | - |
| 61 | AI creates ads for you | AI video ads, ads from a product photo or web link, and saved written ads | WA | - |

### B12: Forms: smarter forms

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 184 | Show or hide form questions based on answers | Showing, hiding or skipping questions inside a form based on earlier answers. | WA | - |
| 181 | Forms with live data | A form cannot pull free slots, prices or stock from your system and show them while being filled. | WA | - |
| 179 | Automatic follow-up after a form is submitted | Open a support ticket from a form | WA | - |
| 189 | File download or redirect after form submit | No web form thank-you page, so no download or redirect after submitting. | IG | - |
| 190 | Protected forms | No access restriction on a form, and there are no Instagram forms. | IG | - |
| 192 | Score leads from form answers | No points or score worked out from form answers. | WA | - |

### B13: Google Sheets, API and AI assistants

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 274 | Google Sheets | No contact sync in either direction, no campaign sent from a sheet, no trigger when a row changes, and orders or chats are not saved unless you build a flow for it. | Both | - |
| 275 | API to control the inbox and chatbots | Cannot assign chats, change chat status, manage staff, add notes, show typing, edit or delete messages, set agent availability, block users or handle comments. | Both | check with wave 51 |
| 280 | API for account health, balance and reports | No API for number health, credit balance, charges or pipeline numbers. | WA | check with wave 51 |
| 273 | Control the account from an AI assistant (MCP) | No assignment, template list, balance check, several accounts at once or ready AI skills. Setting it up is technical. | Both | - |
| 285 | Analytics and ad tracking tool connections | No Google Analytics 4 connection and no Meta Pixel on your store or website. | WA | - |

### B14: More app connections

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 291 | Slack connection | Slack alerts, replying and assigning from Slack. | WA | - |
| 295 | Save customer files to Google Drive | Copying customer documents to Google Drive and logging them in a sheet. | WA | - |
| 282 | Courier and returns app connections | Return Prime and Unicommerce. | WA | - |
| 289 | Loyalty program connections | Eber, Nector, Yuko reward and points messages. | WA | - |

### B15: WhatsApp number set-up and care

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 361 | Connect many WhatsApp numbers to one account | No adding many numbers at once with a result report. | WA | - |
| 362 | Move your number from another provider | Guided steps to move a number from another provider | WA | - |
| 363 | Edit WhatsApp business profile from the dashboard | No bulk edit across many numbers; the WhatsApp display name must be changed in Meta's own manager. | WA | - |
| 385 | Protect the number with a PIN | No screen to turn on or change the PIN later on its own; the manual form tells you to set it in Meta first. | WA | - |
| 373 | Keep personal chats out of the business inbox | No way to keep personal chats out of the inbox or mark someone as internal staff. | Both | shared files |
| 376 | Delete old chats automatically | A retention setting that deletes old chats automatically (there are no call recordings). | WA | owner decides first; shared files |
| 375 | Use two providers on the same number | Sharing a number with another tool is not offered, documented or tested; Connect with Facebook sets the number up for us only. Unsure it works in practice. | WA | owner decides first |

### B16: Help, limits and apps

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 310 | Product guides and training inside the tool | No step-by-step feature walkthroughs or setup demo videos inside the tool. | Both | - |
| 366 | Product news, feedback and early access | No feature voting, public roadmap, early-access switch or bug report with screen recording. | Both | - |
| 367 | Spending limit and spend warnings | AI limit per team member, and choice of warning level | WA | - |
| 372 | Free public tools | Free tools: number-on-WhatsApp check, message without saving, ban risk checker. | Both | - |
| 383 | Your own web address (custom domain) | No custom domain for the dashboard. | WA | - |
| 311 | Type messages offline and send later | No offline typing queue or automatic send when back online. | Both | check with System C |
| 377 | Desktop app for Windows and Mac | No Windows or Mac app to install. | Both | owner decides first |

### B17: Company login and sign-in codes

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 360 | Single sign-on (company login) | No Microsoft login, no SAML, no way to force the whole team to use company login. | WA | check with waves 50 and 51 |
| 371 | Sign in with Google or an emailed code | Sign in with an emailed code, WhatsApp code or Apple | Both | check with wave 41 |

### B18: Billing: pause a plan, automatic top-up

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 364 | Download invoices and manage billing yourself | Pause a plan (billing-only role is wave 51) | Both | owner decides first |
| 369 | Automatic top-up of message credit | No message credit balance and no automatic top-up of messages or AI credits. | WA | after 359 (wallet); owner decides first |

## Small features

### B19: Campaigns: choosing and testing

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 72 | Leave chosen people out of a campaign | No 'opted-in only' choice, no filter for inactive contacts or by country. | WA | - |
| 89 | Check recipients and test before sending a broadcast | No test send for Instagram broadcasts. | IG | - |
| 77 | Campaign calendar | No calendar or month view and no AI-suggested campaigns. | WA | - |
| 78 | Create and submit templates in the dashboard | Create templates through the public API, ready code samples, and copy templates in bulk to another number or workspace | WA | - |
| 76 | Ask customers to share phone number or location | Button that asks a customer for their phone number (also for username-only customers); location request from campaigns | WA | - |
| 82 | Picture, video, file and location headers on templates | No animated GIF header, no clickable title and no app deep-link button. | WA | - |

### B20: Campaigns: pacing and stopping

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 85 | Send large campaigns in paced batches | You cannot set timed batches or the gap between messages yourself. | WA | - |
| 86 | Stop follow-ups once the person replies or buys | Stopping on message read, link click or delivery failure. | WA | - |
| 90 | Broadcast a normal message to recently active people | No free-form WhatsApp broadcast to recently active people. | WA | - |
| 84 | Send campaigns from your own software (API campaigns) | The API cannot attach a different picture or file per send, schedule a send or return a cost estimate. | WA | - |
| 87 | Tracking tags and branded links | Your own branded domain for tracked links | WA | - |
| 88 | Back-in-stock, price-drop and wishlist alerts | No separate 'you still have this on your wishlist' reminder. Works for our built-in store. | WA | - |

### B21: Payments and orders

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 331 | Payments dashboard and status | No CSV export of payments and no API to look up a payment's status. | WA | - |
| 332 | Send a payment request from the chat | Itemised list and expiry date on a payment link | WA | - |
| 336 | Order status messages | No 'out for delivery' message, no cancelled message for orders from our own store, and no product photo in these messages. | WA | - |
| 337 | See and edit store orders beside the chat | Editing, cancelling and refunding open the separate order page; no duplicate-order button; orders held in Shopify or WooCommerce are not managed here. | WA | shared files |
| 338 | Automatic checkout bot | No ready-made bot that takes a cart all the way through address and payment; you have to build it. | WA | shared files |
| 342 | Questions and details asked at checkout | Up to 5 custom questions, not 10; fewer question types. | IG | - |

### B22: Bookings, prices and quotes

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 345 | Booking confirmations and reminders | Choose reminder times and wording | WA | - |
| 346 | Booking limits, fees and management | No cap on bookings per day and no part-payment deposit (only the full price). | WA | - |
| 354 | Send quotes and invoices in chat | The quote is not a document and prices are not locked; no button to send the invoice or receipt to the customer on WhatsApp. | WA | - |
| 350 | Pay-what-you-want and sale prices | No pay-what-you-want (buyer cannot choose the amount). | IG | - |
| 351 | Refund policy and refunded orders | Refund wording is not a pick-list of ready terms; a partial refund keeps download access. | IG | - |
| 349 | Order tracking widget on the store | No general 'report a problem' button. | WA | - |

### B23: Link page and digital products

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 299 | Changeable QR codes | No QR codes whose destination you can change later. | IG | - |
| 300 | Embeds and link previews | No rich preview cards of other websites, no video on the link page, and buttons accept web addresses only (no email or phone buttons). | IG | - |
| 302 | Media gallery | The link-in-bio page itself has no gallery or video; video is YouTube only (no uploading your own). | IG | - |
| 304 | Product pages and shop page | No per-product highlights or FAQs (only a shop-wide FAQ), no custom text on the buy button, no direct "send this product" step on Instagram (cards are typed by hand). | IG | - |
| 305 | Receipts, thank-you message and re-downloading purchases | No sign-in by email code; the email carries no file download link; no custom thank-you note (the wording is fixed); no re-download button in the account page. | IG | - |
| 306 | Reviews and sales count on product pages | No "Verified Buyer" badge; the seller can hide individual reviews; no "number sold" count shown to visitors. | IG | - |
| 307 | Search engine and sharing settings | No separate hand-written search title and description for the shop home or the link page. | IG | - |
| 308 | Several link pages | Cannot create more than one link page. | IG | - |
| 309 | Tip page | No tip page: supporters cannot pay a tip with suggested or any amount. (Staff can send a payment link for a fixed amount from chat, which is not a public tip page.) | IG | - |

### B24: Instagram: everyday tools

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 251 | Follow-up reminder if no click or reply | Switch in the flow builder to track link clicks | IG | - |
| 253 | Starter questions in a new chat | No per-language versions, no drag to reorder and no preview on this screen. | IG | - |
| 254 | Opening message with a button before the link | The opening message is text only (no picture-card version), no rotating opening wordings, and it is not skipped just because a chat is already open. | IG | - |
| 255 | Send voice or audio messages | On Instagram you cannot record a voice note in the browser and files are not converted to the right format for you. | IG | - |
| 256 | Always-visible menu in the DM | No separate menu per language. | IG | - |
| 257 | Delay before replying so it feels human | No random delay (for example 0 to 60 seconds); no typing pause before ordinary automation messages. | IG | - |
| 259 | Quick reply buttons | 11 options rather than 13; no forms on Instagram. | IG | - |
| 263 | DM queue when limits are hit | No screen or banner showing how many are waiting. | IG | - |
| 264 | Preview and test an automation before going live | No test code or QR code to try it from another account; no pane dedicated to testing a sample comment. A test username only works if that account has already been in contact. | IG | - |
| 265 | Block people or exclude them from automation | No "mark as spam" action and no excluding a whole group or folder of people in one setting. | IG | - |
| 266 | Like comments, story replies and DMs | Cannot like or unlike comments or posts, and nothing is liked automatically. | IG | - |
| 269 | Short link rotation | No rotating of short links between messages. Tracked links exist but each is simply our own redirect address. | IG | - |

### B25: Forms: answers and templates

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 180 | Form completion reports | No sent-versus-completed rate, drop-off or time-taken report, and no one-click retargeting of people who completed. | WA | - |
| 182 | View and export form answers | Date filter and Excel file for form answers | WA | - |
| 183 | Events and registrations | No waitlist and no dedicated one-off events with their own registration list. | Both | - |
| 186 | Alerts for new submissions and bad feedback | No built-in submission alert switch, no SMS notice, and no ready low-rating alert or follow-up (it has to be built as a flow). | WA | - |
| 187 | Collect a delivery address in chat | The in-chat address form is not pre-filled and does not offer saved addresses; India only. | WA | - |
| 188 | Email verification on forms | No emailed 6-digit code to prove the address is real and no 'verified' mark on answers. | IG | - |
| 191 | Ready-made form templates | Ready-made booking, loan, insurance, feedback or lead form templates and free builder tools. | WA | - |

### B26: Reports, ads and API extras

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 317 | AI agent performance report | No after-hours or language coverage, no leads generated, no text versus voice split. | WA | - |
| 320 | Set your own sales goals and conversion events | No money value on your own named goals, the attribution windows cannot be changed, and your own goals are counted only from flow steps, not automatically from bookings or orders. | WA | - |
| 323 | Estimate of money saved | No estimate of money saved by AI or free messages and no comparison with staff wages. | Both | - |
| 326 | Shareable public results report | No public link to show your results to brands. Reports can only be shared with members of your own team. | IG | - |
| 55 | Message people who fill a Facebook lead form | Copy each lead to Google Sheets | WA | - |
| 58 | Choose what counts as an ad conversion | Send a conversion on a tag, template, cart or keyword without a flow; retry button for failed events | WA | - |
| 67 | Custom greeting and quick questions for ad clickers | Separate tap-to-ask questions for each ad shown before the first message is sent. | WA | - |
| 279 | Send or fetch data with a web request step | Cannot paste a cURL command to fill the step. | IG | shared files |
| 290 | Safety controls for AI assistant access | No preview of audience size and cost, no log of what the assistant did, and single messages are not confirmed first. Levels are set in a technical settings file, not on a screen. | WA | - |
| 293 | Export the list of team users | No download of the team user list as a file (the full workspace export does not include users). | WA | - |

### B27: Setup and support

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 365 | Price calculator | No calculator for monthly cost before buying. | Both | - |
| 370 | Number health and quality status page | No export of the list of numbers; business verification status is only covered by a green-tick checklist. | WA | - |
| 374 | Set account and personal time zones | The personal time zone applies to your notifications, not to every time shown. | Both | - |
| 378 | Guided getting-started checklist | No prompt for Android users to switch to a proper browser. | IG | - |
| 380 | Private expiring links for files | You cannot make a share link and choose how long it lasts (10 minutes to 7 days). | Both | - |
| 382 | Warnings and one-click reconnect when the connection breaks | No email alert when the connection breaks. | IG | - |
| 384 | Add India seller compliance details | India seller legal and grievance-contact details required by Meta. | WA | - |

## Large features

One feature is one batch. Each part is its own pull request, behind a switch that is off, so a part can go live before the next one starts. The parts are a first proposal; the design step may change them.

| Batch | No. | Feature | Still missing | Parts, in order | Note |
|---|---|---|---|---|---|
| B28 | 185 | Take orders through a form | A form cannot list products with prices, check stock or take payment. | 1. Products with prices in a form<br>2. Stock check<br>3. Pay for the order | - |
| B29 | 334 | Third-party checkout tool connections | GoKwik, Shopflo, Razorpay Magic, Cashfree, Shiprocket checkout, Breeze connections. | 1. One checkout tool, chosen by customer demand<br>2. Orders and payment status back<br>3. Next tools, one at a time | - |
| B30 | 276 | Marketing automation tool connections | CleverTap, MoEngage, WebEngage, Klaviyo and Kit (Mailchimp is built) | 1. One tool first: CleverTap or MoEngage<br>2. Contacts and events in both directions<br>3. WebEngage, Klaviyo and Kit | - |
| B31 | 277 | Help desk connections | No Zoho Desk, Freshdesk or HubSpot link. | 1. Freshdesk<br>2. Zoho Desk<br>3. HubSpot tickets | - |
| B32 | 278 | Accounting and billing software connections | No Tally, Zoho Books, Swipe or Wafeq connection. | 1. Zoho Books invoices<br>2. Tally export<br>3. Swipe and Wafeq | - |
| B33 | 355 | Subscriptions and recurring payments | Subscriptions and recurring payments for your customers | 1. Razorpay subscription link from a chat<br>2. Status, reminders and failed payments<br>3. Plans on the shop page | - |
| B34 | 357 | Product recommendations per customer | No recommendations worked out for each person and no automatic product messages picked for them. | 1. "Bought together" by simple rules<br>2. Picks per customer<br>3. Automatic product messages | - |
| B35 | 59 | Track chats from Google ads and report back to Google | No tracking of Google ad chats or reporting back to Google. | 1. Save the Google click number with the chat<br>2. Show Google ad chats in reports<br>3. Send sales back to Google | - |
| B36 | 359 | Prepaid message wallet with top-up | A prepaid message wallet, UPI or card top-up, recharge links. | 1. Owner decides on money rules<br>2. Balance and history<br>3. Top-up by UPI or card<br>4. Take message charges from it | owner decides first |
| B37 | 379 | Help centre and contact form for your own customers | Help articles for your customers, a chat widget to show them in, and a contact form. | 1. Articles and a public help page<br>2. Articles in the chat widget<br>3. Contact form | - |
| B38 | 283 | Other online store platform connections | Amazon SmartBiz, JoonWeb, OpenCart, VTEX. | 1. OpenCart<br>2. Amazon SmartBiz<br>3. VTEX and JoonWeb | - |
| B39 | 281 | Browser extension | Extension to start WhatsApp chats or save contacts from web pages, phone number detection, Zoho popup, LinkedIn save. | 1. Start a chat from a web page<br>2. Find phone numbers on a page<br>3. Save contacts | - |
| B40 | 287 | Embed the chat inside your own software | No embeddable inbox. | 1. Safe sign-in for an embedded inbox<br>2. Inbox in a frame<br>3. Settings and allowed websites | shared files |
| B41 | 292 | Connect any other chat channel yourself | Cannot plug your own messaging channel into the inbox. | 1. Receive messages by API<br>2. Send replies out<br>3. Set-up screen and guide | shared files |
| B42 | 83 | RCS messages and ads | Picture cards, carousels and two-way RCS chats, after wave 44 adds basic RCS sending | 1. Picture cards<br>2. Carousels<br>3. Two-way chats | after wave 44 |
| B43 | 381 | Raise your sending limit by uploading business documents | Cannot upload GST or business documents to raise the limit. | 1. Confirm what Meta accepts<br>2. Upload and checks<br>3. Status screen | owner decides first |
| B44 | 288 | Industry software connections | Edmingle, TagMango, Zenoti, Investwell. | 1. The one customers ask for most<br>2. The others, one at a time | - |
| B45 | 368 | White-label and reseller portal | No white-label or reseller portal: no own logo, domain or prices, no managing client accounts, margins or shared wallet. | 1. Owner decides on the reseller plan<br>2. Own logo and domain<br>3. Client accounts<br>4. Prices and margins | owner decides first |
| B46 | 284 | Partner API and white-label | No partner API, client account management, SDK or white-label. | 1. Client account management<br>2. Partner API<br>3. SDK and guide | owner decides first |
| B47 | 66 | Create Google ads from the dashboard | Creating Google search or Performance Max ads, AI keywords, pin code targeting, negative keywords, search volume ideas, budget suggestions. | 1. Connect a Google ads account<br>2. Search ads<br>3. Keywords, places and budgets<br>4. Performance Max | - |
| B48 | 68 | Pay for ads from a prepaid wallet in the tool | Prepaid ad wallet, top-up in the tool, creating a Google ad account, AI creative charges. | 1. Uses the wallet (359)<br>2. Ad top-up<br>3. Google ad account and charges | after 359 (wallet); owner decides first |
| B49 | 296 | Courses | No online courses (no lessons or course area). Only single downloadable files can be sold. | 1. Course and lessons<br>2. Sell and give access<br>3. Progress and certificates | - |
| B50 | 303 | Paid challenges | No paid challenges. | 1. Challenge page and payment<br>2. Daily tasks<br>3. Results | - |
| B51 | 286 | App marketplace with add-on integrations | App marketplace with add-ons from other developers | 1. Rules for outside developers<br>2. Listing and install<br>3. Review and removal | owner decides first |
| B52 | 294 | Mobile app software kit and push notifications | A software kit for your mobile app and push messages to your customers. | 1. Push messages to a customer app<br>2. Android and iPhone kits<br>3. Guide | check with System C; owner decides first |
