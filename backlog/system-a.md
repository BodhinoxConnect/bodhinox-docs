# Backlog for System A, Alpha

**The owner, 31 December 2026:** System A stops after A07. A08 to A51 go to System C, see [NOT-BUILT-B-AND-C.md](NOT-BUILT-B-AND-C.md).

**Areas:** inbox and team, contacts, chatbots and flows, AI, channels and calling

**Newest rule, the owner, 26 December 2026 about 09:10: do NOT merge anything into `main`.** Work on the branch of each task, open the pull request, keep every branch up to date with `main` and ready to merge; "I will merge them all into main at once after I am back." Do not stop to wait for a review by the owner; own tests and automated reviews stay. This replaces "Yes, merge when green".

**Status:** building since 26 December 2026. The owner, 26 December 2026: "once these 10 is done then continue with all other features that is system A plan proceed to build". So after A01 go on with A02, A03 and so on, in order, without a new start word for each batch. Still check each batch in the code first and make its page. Leave out what is marked "owner decides first" or waits for a paused wave, and list it for the owner. Merging: the owner, 26 December 2026: "Yes, merge when green". This covers every System A backlog batch (A01 to A51) without asking, once its checks are green, its review is clean, and a database backup and a `live-before-...` tag exist. Not during the freeze, 29 December 2026 to 1 January 2027. Later the same day, going to sleep: "once the System A 10 is completed proceed with all the task which is assigned in the System A ... proceed with out any approvals". So do not stop for questions: take the recommended choice, write it on the batch page, and go on. Items that cost money, need keys or an outside company, or are marked "owner decides first" are skipped and listed, not decided. Read [README.md](README.md) first: it holds the split, the order and the rules.

Order: small features first (A01 to A10), then medium, then large.

All 385 features of both systems with their state: [ALL-FEATURES.md](ALL-FEATURES.md).

## Batches

| Batch | What | Features | Status |
|---|---|---|---|
| [A01](A01.md) | Everyday chat tools | 10 small | LIVE 26 December 2026, switches off |
| [A02](A02.md) | Writing and sending in a chat | 10 small | Built, merging one at a time (316, 323) |
| [A03](A03.md) | Finding chats and working as a team | 10 small | Built, merging one at a time (336, 346) |
| [A04](A04.md) | Automatic replies, closing and labels | 10 small | Built, merging one at a time (341, 348, 352) |
| [A05](A05.md) | Flows: starting them and new steps | 9 small | Built, merging one at a time (325) |
| [A06](A06.md) | Flows: managing them, and entry links | 11 small | Built, merging one at a time (359, 365, 367) |
| A07 | Contacts: table, tags and files | 9 small | Being built since 31 December 2026, see [A07.md](A07.md) |
| A08 | Contacts: groups, sources and consent | 8 small | Not started |
| A09 | AI: how it speaks and when it stops | 8 small | Not started |
| A10 | AI: small helpers | 8 small | Not started |
| A11 | Inbox: status, helpers and reply times | 6 medium | Not started |
| A12 | Inbox: staff, brands and privacy | 6 medium | Not started |
| A13 | Inbox: richer messages | 5 medium | Not started |
| A14 | Contacts: import, merge, files and history | 6 medium | Not started |
| A15 | Contacts: behaviour groups and opt-ins | 5 medium | Not started |
| A16 | Flows: new triggers and actions | 6 medium | Not started |
| A17 | Flows: templates, reuse and languages | 8 medium | Not started |
| A18 | AI: better knowledge | 5 medium | Not started |
| A19 | AI: understands more | 6 medium | Not started |
| A20 | AI: control and testing | 6 medium | Not started |
| A21 | AI: sets up and writes | 6 medium | Not started |
| A22 | AI for sales and returns, and channel extras | 6 medium | Not started |
| A23 to A51 | Large features, one batch each | 29 large | Not started |

## Small features

### A01: Everyday chat tools

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 219 | Search inside one chat | No search box limited to the open chat and no next/previous stepping through matches. | Both | - |
| 204 | Copy a link to a chat or message | No copy-link button and no link to one exact message. | Both | - |
| 227 | Forward messages to another chat | No way to forward one or many messages to another chat. | WA | - |
| 246 | Star or tag single messages | No way to star, bookmark or tag a single message, and no starred list. | Both | - |
| 231 | See all files from a chat in one place | No files tab listing every attachment; documents and voice notes are not in the viewer; no search by name or jump to the message. | Both | - |
| 225 | Delete or clear chats | No button to delete or clear one chat while keeping the contact. | Both | - |
| 210 | Sort the chat list | No sort menu: cannot order by oldest, longest waiting or longest open. | Both | - |
| 213 | Mark chats as unread | The unread mark is shared by the whole team, not per person. | Both | - |
| 242 | Mute a chat for yourself | Cannot mute one chat or several chats. | Both | - |
| 215 | Quote a message and react with emoji | Bold or italic text formatting is not shown as formatting in the inbox. | Both | - |

### A02: Writing and sending in a chat

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 220 | Send photos, videos, audio and documents in chat | No drag-and-drop or paste, and photos are not automatically resized. | WA | - |
| 241 | Link preview in text messages | Link preview card with image and title, and removing it before sending. | WA | - |
| 244 | Send location, contact cards and stickers | Cannot send contact cards or stickers, and a contact card a customer sends shows as an unsupported message. | WA | - |
| 201 | Record and send voice notes | No playback speed control, background playing or translation of voice notes. | Both | - |
| 226 | Delivery and read status on each message | Does not show when a voice note was played. | WA | - |
| 209 | Show customers that you are typing | Show the customer that a team member is typing | Both | - |
| 234 | Shared file library for chats | Cannot attach a library file to a saved reply (saved replies are text or button messages). | Both | - |
| 200 | Pictures and files inside saved replies | Plain text saved replies cannot carry files; no audio; only one attachment per reply. | Both | - |
| 214 | Personal and shared saved replies | No private replies that only one agent can see. | Both | - |
| 232 | Send a template to one person from the inbox | No starred or recently used templates. | WA | - |

### A03: Finding chats and working as a team

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 233 | Send returning customers to the same agent | New chats are not routed to the contact's owner, and there is no call routing. | Both | - |
| 235 | Show the agent name to the customer | The customer does not see the staff member's name; no editable display name or signature. | WA | - |
| 236 | Tell an agent when a chat is assigned to them | No email or WhatsApp message for a new assignment (email and push cover other events such as new messages in your chats). | Both | - |
| 202 | Add team members | The invite is a link you share yourself; it is not sent for you to an email or phone number. | IG | - |
| 207 | See which teammates are online | The assign menu does not show how many open chats each person has. | Both | - |
| 216 | Rearrange or hide parts of the inbox | Cannot hide menu sections, reorder side-panel cards, or set the inbox to open on own chats. | Both | - |
| 196 | Saved custom inbox views | Saved views are private only: cannot share with the team, set a team default, or group them in folders. | Both | - |
| 205 | Keyboard shortcuts and quick actions | No keyboard shortcuts to close or assign a chat, no several chats open in tabs, no reply from a preview. | Both | - |
| 195 | Search all chats and message text | Search private notes, tickets, emails and Instagram usernames in the inbox search | Both | - |
| 222 | Unread counts and notification centre | No archive of alerts and no unread number on the browser tab. | Both | - |

### A04: Automatic replies, closing and labels

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 237 | Automatic holding reply when a customer waits too long | Automatic "please wait" message when a customer waits too long or nobody is online | Both | - |
| 203 | Close quiet chats automatically | Cannot set a time in minutes (smallest is 1 hour). | Both | - |
| 229 | Record why a chat was closed | Picking a reason or category when closing, and making it compulsory. | Both | - |
| 198 | Labels on chats | A rule that allows only one topic label per chat | Both | - |
| 206 | Rules that tag, flag or archive messages automatically | No rule that archives or ignores chosen senders. | Both | - |
| 238 | Automatic labels that sort incoming chats | No custom matching conditions for chat labels. | Both | - |
| 224 | Choose which messages open a chat in the inbox | No switches to choose which message types open a chat. | IG | - |
| 197 | Follow-up reminders on chats | No email reminder and no reminder on a single message. | Both | - |
| 218 | Schedule or repeat a chat message | No repeating messages, no pause or duplicate, no quick time choices for scheduled replies, no polls or contact cards. | Both | - |
| 249 | Inbox stays in step with Instagram | Show when a customer edits a message, on WhatsApp and Instagram (deleted messages are built) | IG | - |

### A05: Flows: starting them and new steps

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 140 | Agents start a flow with one button | Start a flow, automation or sequence for one customer with a button in the chat | WA | - |
| 139 | Act just before the 24-hour reply window closes | No automatic message or flow that fires just before the window closes. | WA | - |
| 118 | Start a flow when contact tags, fields, lists or stage change | Start a flow when a contact joins or leaves a list | WA | - |
| 136 | Opt customers in or out from a bot | No bot step that records WhatsApp marketing opt-in or opt-out (a button tap in a bot does not save consent; the opt-in starter flow says the answer is not saved). | WA | - |
| 141 | Bot creates a unique coupon or booking code | No flow step creates a random coupon or booking code and saves it on the contact. | WA | - |
| 126 | Check answers and ask again if wrong | Skip a question when the answer is already known | IG | - |
| 120 | Branch a flow on answers, tags, fields or actions | No direct 'new versus returning contact' check (only separate first-message and new-contact triggers). | IG | - |
| 121 | Control how often a customer can enter a flow | Waiting time before the same person can enter a flow again, on all flows | WA | - |
| 116 | Send media, location, contact card or template from a flow | No flow step for a map pin or a contact card, and audio is a file rather than a recorded voice note. | WA | - |

### A06: Flows: managing them, and entry links

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 115 | Visual flow builder | Random split allows 2 to 6 paths, not up to 12. | IG | - |
| 123 | Manage flows: on or off, drafts, tags and overview | One switch to turn all keyword replies off at once, favourites or tags on flows, and a flow-chart view of the older automation rules. | WA | - |
| 127 | Copy an automation | Export a bot to a file, import it, and copy all automations to another workspace | IG | - |
| 128 | Flow actions on contacts and chats | A flow cannot delete the contact. Only two chat statuses (open, resolved) can be set. | IG | - |
| 130 | Organise and search automations | No search by Instagram post link. | IG | - |
| 135 | Choose which automation wins when several match | Changing the priority yourself or dragging to reorder. | IG | - |
| 145 | Rules that run when something changes on a contact | Rules that fire on a sequence change or on a date held on the contact. | IG | - |
| 146 | Time messages by hours, time zone or a saved date | Uses one chosen time zone, not each contact’s own. | IG | - |
| 100 | Tracked DM links that start a chosen flow | No QR codes and no passing extra data such as an affiliate ID. | IG | shared files |
| 107 | Help setting up a WhatsApp username | Screen to reserve your WhatsApp business username, with a guide | WA | - |
| 112 | Manage collaboration post invites | Cannot list, accept or decline Instagram collab post invitations. | IG | - |

### A07: Contacts: table, tags and files

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 149 | Export contacts including usernames | The file has no WhatsApp username or Instagram username column. | IG | - |
| 155 | Work with customers who show a username instead of a phone number | Username-only customers in the contact export and the public API (campaigns are fixed) | WA | - |
| 163 | Import report showing which rows failed | No history of past imports; the report is gone once the window is closed. | Both | - |
| 172 | Bulk actions on contacts | No bulk add to a sequence; bulk unsubscribe covers Instagram only, not WhatsApp. | Both | - |
| 150 | Manage tags: colours, descriptions and clean-up | No emoji or description on a tag and no bulk edit or delete of tags. | Both | - |
| 152 | Delete or archive contacts | No archive that hides a contact and can be restored. | Both | - |
| 176 | Saved views of the contact table | No named saved views that keep filters, sort order and columns together; sort is not remembered. | Both | - |
| 175 | Save several addresses per contact | Staff cannot see or edit these addresses on the contact page, and they are not used for orders placed in chat. | Both | - |
| 170 | Automatic activity details on each contact | No active/inactive label, no count of templates or normal messages sent, no count of times a human was asked for. | Both | - |

### A08: Contacts: groups, sources and consent

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 154 | Segments and audience filters | Filter by the automation that brought the person, or by their comments | IG | - |
| 156 | Automatic tags showing where a contact came from | No automatic source tags (first message, QR scan, web page, API, broadcast) and no automatic tag per import batch. | Both | - |
| 164 | Lead qualification and scoring by bot or AI | A list of only hot or AI-captured leads that you can sort, filter and export by score. | WA | - |
| 165 | One customer profile across channels | Not matched or merged automatically when the phone number is the same; email is not a chat channel. | Both | - |
| 166 | Opt-in and opt-out by keyword or button | Opt-out report (own keywords and confirmations are built) | WA | - |
| 167 | Ready-made smart audiences | One-tap groups: active, inactive, at risk (best-customer groups are built) | Both | - |
| 173 | Consent, opt-out and personal data requests | A consent tick collected in a WhatsApp form is not automatically saved as marketing consent. | Both | - |
| 178 | Update contact details from incoming data | Save columns of a campaign file to the contact | Both | - |

### A09: AI: how it speaks and when it stops

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 16 | Make automatic replies feel human | Break a long reply into up to 3 short messages, and a delay setting | WA | - |
| 26 | Set the AI name, greeting, tone and reply length | No reply-length setting (short, medium, long); the greeting is a suggestion the AI may use, not a fixed first message; the starter is a template, not AI-written. | WA | - |
| 49 | Choose AI name, tone, reply length and emojis | No separate reply-length or emoji control and no optional 'written by AI' note. | IG | - |
| 30 | AI closes finished chats by itself | The AI asks if the question is solved, reminds once if silent, then closes the chat | WA | - |
| 33 | AI marks which messages still need an answer | AI does not decide whether a reply is really needed (a thank-you still counts); no WhatsApp groups. | WA | - |
| 39 | Limit what the AI may talk about or say | Tick-list of allowed topics (today you write the limits as instructions) | IG | - |
| 38 | Hand a chat to the AI agent by rule or by staff | The simple comment-reply rules only send fixed text; routing to AI needs a flow. | IG | - |
| 25 | Ready-made AI agent templates | No ready receptionist, returns, admissions, KYC or hiring agents. | WA | - |

### A10: AI: small helpers

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 7 | AI starts automations by meaning instead of keywords | Meaning matching does not work on comment triggers (words only), and a flow cannot branch on a plain-language condition. | IG | - |
| 23 | AI writes public replies to comments | Replies do not use your knowledge base. | IG | shared files |
| 28 | Use your own AI provider key | Use your own Gemini key (today Gemini runs on the platform key) | IG | - |
| 37 | AI writes the FAQ list from your website | The AI does not write a list of questions and answers for you. | Both | - |
| 42 | AI asks for feedback after a purchase | It is a fixed automatic message, not the AI agent asking; the AI has no feedback skill for other purchases. | WA | - |
| 43 | AI builds an audience filter from a sentence | Not offered for Instagram broadcasts. | IG | shared files |
| 47 | AI sets reminders from plain words | Typing something like 'call at 6:30' and having a reminder created automatically. | WA | - |
| 50 | History of what the AI replied | Cost per reply is shown as tokens, not as AI credits. | IG | - |

## Medium features

### A11: Inbox: status, helpers and reply times

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 194 | Open, closed and resolved chat status | A "Pending" chat status | Both | - |
| 211 | Add helpers to a chat without handing it over | No way to add named helpers or collaborators to a chat. | Both | - |
| 199 | Mention a teammate in a note | No separate mentions view, a mention does not give access to a chat the person cannot see, and no comment on one message or files in notes. | Both | - |
| 230 | Reply-time targets with alerts and escalation | List of late replies, several escalation levels, alerts for priority messages, overdue banner | Both | - |
| 245 | Share chosen messages with someone outside by web link | Turning chosen messages into a shareable web page, deleting it, and view history. | WA | - |
| 248 | Tell automated messages apart from human ones | Shows names rather than the agent's photo. | IG | - |

### A12: Inbox: staff, brands and privacy

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 212 | Hide sensitive information in messages | No masking or blocking of card, Aadhaar or PAN numbers in chats and no blur on images. | Both | owner decides first |
| 208 | Several WhatsApp numbers in one inbox | Staff cannot each connect their own number; an admin connects numbers and chooses who can use them. | WA | - |
| 193 | Manage staff accounts | No suspend or restore, no CSV bulk add or bulk delete, no resend (you make a new link), no phone code, no hand-over of a leaver's contacts. | Both | check with wave 50 |
| 239 | Extra details and reporting lines for team members | No branch or employee ID fields, no custom staff fields, no who-reports-to-whom. | Both | check with wave 50 |
| 240 | Group channels and saved replies by brand | No brands: numbers are not grouped by brand in the sidebar and saved replies cannot be split or reordered by brand. | Both | - |
| 247 | Team chat between staff | No general staff chat or direct messages between colleagues, and cannot attach customer messages or tickets to them. | Both | - |

### A13: Inbox: richer messages

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 217 | Saved replies with buttons, menus, polls or forms | No polls. A form cannot be stored as a saved reply. | WA | - |
| 221 | Type a normal message after the 24-hour window has closed | A typed message is not wrapped in a template and delivered after the window closes. | WA | - |
| 228 | Reactions, quoted replies, typing and read receipts | Read status for Instagram, and typing sign while staff type | IG | - |
| 243 | Send and receive photos, video, voice, files and stickers | Cannot send stickers or GIFs, the only file type that can be sent is PDF, and large or unsupported items are not turned into a link. | IG | - |
| 250 | See where others tag or mention you | No list of tagged posts, no notice of @mentions in comments or captions, no public reply to them. | IG | - |

### A14: Contacts: import, merge, files and history

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 148 | Contacts, custom fields, import and export | No Excel files or paste from a spreadsheet; no multi-choice fields; no per-role hiding of fields; owner cannot be set during import; export is a download only (not emailed), up to 50,000 rows. | Both | - |
| 153 | Import contacts from the phone address book | Import from a phone address book or VCF file (phone-app numbers already bring their contacts) | WA | - |
| 157 | Find and merge duplicate contacts | Cannot choose field by field which value wins; no automatic merge when a number becomes known. | Both | - |
| 162 | Files stored on a contact | Cannot upload or keep documents on the contact’s record. | Both | - |
| 151 | Contact history timeline | Show campaigns, automations, chat owners and tasks in the contact history | Both | - |
| 171 | Bring in past chats and contacts | Bring in old Instagram chats and contacts (WhatsApp phone-app history is built) | IG | - |

### A15: Contacts: behaviour groups and opt-ins

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 159 | Segments based on customer behaviour | Segments by last active date, device, website visits, and Shopify or WooCommerce purchases | WA | - |
| 177 | Segments based on dates | No yearly segments (birthdays, anniversaries) and no segment on the gap between two dates. | Both | - |
| 160 | Collect opt-ins on your store or with a link | Opt-in box for the Shopify checkout, and Meta opt-in link (pop-ups are built) | WA | shared files |
| 161 | Control who can see each contact list | No private lists or per-person access to a list. | Both | after wave 50 |
| 174 | Find and check contact email addresses | No email lookup and no check of whether an address will deliver. | Both | owner decides first |

### A16: Flows: new triggers and actions

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 125 | Start a flow on chat events | Triggers for chat closed or reopened, closed with bad mood, a team member sending, message delivered, read or failed, reactions, edits, deletes and new groups. | WA | - |
| 114 | Add tags and update contact or order records from a flow | Cannot edit order records or separate company records, cannot look up a contact by ID, and no flow-based lead scoring (cannot add points to a contact). | WA | - |
| 119 | Automation actions for the team: notes, alerts, email, tasks and message clean-up | No internal note or @mention step, no send-email step, no create or complete task step, no forwarding or deleting messages. | WA | - |
| 132 | Run automations on a schedule | Pick people by how long they have been quiet, and run over deals or orders | WA | - |
| 137 | Start a flow from an email, link click or meeting booking | Start a flow from an email or a link click (bookings are built) | WA | - |
| 133 | Track flow results and download answers | Money value on a logged goal, ending the flow when a goal is reached, and downloading the answers a bot collected. | WA | - |

### A17: Flows: templates, reuse and languages

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 113 | Ready-made chatbot and automation templates | Making and saving your own templates, packaging flows to share or sell to clients, and a new-follower template. | Both | - |
| 122 | Link flows together and jump between steps | Returning to the first flow after a sub-flow finishes, and a loop step with a set number of repeats. | WA | - |
| 124 | Reusable blocks, variables and saved replies across flows | No saved groups of steps to drop into a flow, saved replies cannot be reused inside flows. | WA | - |
| 134 | AI writes and times follow-ups | The AI writes and times follow-ups from the chat | WA | - |
| 142 | Bot replies in the customer's own language | Flow messages cannot be written in several languages and picked per customer; contacts have no language field. | WA | check with wave 56 |
| 147 | Link buttons and card carousels without a template | Link button in WhatsApp flow steps (the card carousel is built) | WA | - |
| 144 | Follow a lead from Instagram on to WhatsApp | No automatic follow-up sent on WhatsApp after capture on Instagram. | Both | shared files |
| 99 | Move Instagram leads to WhatsApp | If the number already belongs to another contact it is not saved or merged automatically. | Both | shared files |

### A18: AI: better knowledge

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 2 | AI answers common questions | Cannot send images or files in its answers. | IG | - |
| 5 | Your own fixed question-and-answer pairs | Attachments on exact answers, and import or export of many answers at once | WA | - |
| 9 | Find and fix gaps in the AI knowledge base | No weekly suggestions from good and bad chats, no duplicate or outdated detection, no AI-drafted tidy-up, no editable wiki with version history. | WA | - |
| 18 | AI learns from your past chats | No import of old chats, cannot add a chosen message to knowledge, no automatically drafted FAQs, no learning from best-rated chats. | WA | - |
| 51 | Show help articles inside a chat | No help-centre articles for your customers, and no way to pick an article and drop it into a chat. | WA | - |

### A19: AI: understands more

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 3 | AI remembers each customer and the conversation | No long-term memory of past chats, nothing shared across channels, no memory templates; history length is not shown as a setting. | Both | - |
| 4 | AI scores customer mood and satisfaction | A mood or satisfaction score per chat, reasons, a mood filter and an alert when it drops. | WA | - |
| 13 | AI reads photos, files and form answers customers send | AI cannot read photos, receipts or PDFs, has no per-photo charge, and sends no polite 'I cannot read that' reply. | WA | - |
| 19 | AI reviews chats for topics, problems and spam | Report of topics customers ask about, a quality score per chat, weekly coaching for agents, flags for angry customers and competitor mentions | WA | - |
| 20 | AI searches the internet while replying | Live web search while replying (WhatsApp and Instagram) | WA | owner decides first |
| 8 | Ask questions about your own data and get reports | Cannot type your own question and get an answer, table or chart. | WA | shared files |

### A20: AI: control and testing

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 10 | Set rules and procedures the AI must follow | No separate blocked-topic list, no maximum discount with manager approval, no step-by-step playbooks per situation. | WA | - |
| 17 | Test the AI before going live | Test on your own Instagram with a code, and saved test cases | IG | - |
| 24 | Manage AI agent versions and copies | No draft versus published versions, no version history or restore, no export/import to a file or copy to another channel with training. | WA | - |
| 27 | Several AI agents with different jobs that pass chats between them | No routing to a particular AI agent by what the customer wants, and AI agents do not pass chats to each other. | WA | - |
| 48 | AI skills you switch on or describe yourself | No on/off skill library such as 'book' or 'qualify leads' (lead capture goals are Instagram only), and the one-sentence fill is a simple template rather than a skill drafted by AI. | WA | - |
| 52 | Take over from or hand back to Meta's built-in AI agent | Handover trigger when Meta's AI passes a chat to your team or takes it back. | WA | shared files |

### A21: AI: sets up and writes

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 14 | AI sets up your AI agent for you | AI writing the agent's role, instructions and business profile from your website or description, follow-up questions and a plan to approve. | WA | - |
| 15 | AI suggests wording for replies and DMs | No AI help inside the flow builder to write several public reply ideas or DM variations, or to change tone, length or language of a message. | IG | - |
| 22 | AI sets itself up from your past posts and chats | Learning your voice from your Instagram bio, comments, past posts and inbox, and drafting tone and sample replies. | IG | - |
| 35 | AI rewrites rejected templates and resubmits them | The AI rewrites a rejected template and sends it to Meta again by itself | WA | shared files |
| 36 | AI suggests which campaigns to run next | The AI does not propose campaign ideas on its own from customer questions, your website, holidays or similar brands. | WA | shared files |
| 44 | AI fills in extra information for each contact | AI does not research or generate a value for each contact (no industry, size or AI column in the contact list). | WA | - |

### A22: AI for sales and returns, and channel extras

| No. | Feature | Still missing | Channel | Note |
|---|---|---|---|---|
| 21 | AI sells and recommends products in DMs | No reading of customer mood, and no ready checkout link created in the chat. | IG | shared files |
| 31 | AI handles return requests and checks who owns an order | The AI does not check a return against your policy to decide whether it is allowed. | WA | shared files |
| 45 | AI opens support tickets from plain-word rules | The AI opens a support ticket from rules written in plain words (tickets themselves are built) | WA | - |
| 101 | Work alongside other apps connected to the same account | No way to choose which app handles a conversation or take it back, and no warning that another app is blocking replies. | IG | - |
| 108 | Send a call button or tap-to-call link | Tap-to-call link for websites, and a call button in normal chat messages | WA | - |
| 110 | Web and app push notifications | No push notifications to website or app visitors. | WA | check with System C |

## Large features

One feature is one batch. Each part is its own pull request, behind a switch that is off, so a part can go live before the next one starts. The parts are a first proposal; the design step may change them.

| Batch | No. | Feature | Still missing | Parts, in order | Note |
|---|---|---|---|---|---|
| A23 | 6 | AI books, moves and cancels appointments | The AI itself books, moves and cancels in the chat (today it gives free times and a link) | 1. Book a free time in the chat, customer confirms first<br>2. Move and cancel an own booking<br>3. Show AI bookings in the calendar and reports | - |
| A24 | 1 | AI agent trained on your website and files | Excel uploads, live Google Sheets, separate knowledge per agent, automatic re-reading of the website, choosing pages, reading Notion or Confluence | 1. Excel files and automatic re-reading of the website<br>2. Separate knowledge per AI agent, choose pages<br>3. Live Google Sheets<br>4. Notion and Confluence | - |
| A25 | 29 | AI asks before changing data or taking money | AI actions that ask the customer to confirm first, a sensitivity setting and a list of AI actions in the chat. | 1. Customer confirms before the AI changes anything<br>2. List of AI actions in the chat<br>3. Sensitivity setting | - |
| A26 | 98 | Choose who rings on an incoming call | Choose who rings: round robin, everyone, the owner, or a team | 1. Ring everyone or the contact owner<br>2. Take turns and teams<br>3. Report of who answered | - |
| A27 | 103 | Handle missed calls with an automatic message or call-back | Voicemail and a "call me back" request (missed-call message is built) | 1. "Call me back" request that makes a task<br>2. Voicemail recording and playback<br>3. Link it to missed-call messages | - |
| A28 | 104 | Searchable call recording library with export and auto-delete | One searchable list of recordings with export; AI call notes with next steps and mood (recording and transcripts are built) | 1. One searchable list<br>2. Export and automatic deletion<br>3. AI notes with next steps and mood | - |
| A29 | 117 | Start a flow from a phone or WhatsApp call | Start a flow from an incoming, ended or missed WhatsApp call, or call a customer from a flow | 1. Start a flow on a missed or ended call<br>2. Start on an incoming call<br>3. Call a customer from a flow | check with System D |
| A30 | 138 | Start a flow when CRM records, tickets or tasks change | Start a flow when a CRM record, ticket or task changes | 1. Start on ticket and task changes<br>2. Start on deal changes<br>3. Start on changes from an outside CRM | check with waves 56 and 57 |
| A31 | 131 | Ready app connectors inside flows | Ready blocks for HubSpot, Zoho, Salesforce and Zoom, a Shopify order lookup block, and loops over lists. | 1. Loop over a list<br>2. Shopify order lookup step<br>3. HubSpot, Zoho and Salesforce steps<br>4. Zoom step | check with waves 56 and 57 |
| A32 | 129 | One flow that uses several channels | One automation cannot mix WhatsApp, SMS, email, RCS, push or voice, or have different wording per channel. | 1. Choose the channel for each step<br>2. Different wording per channel<br>3. Move to the next channel when one cannot be used | after waves 40 to 44 |
| A33 | 143 | Chatbots and comment automation for Facebook Messenger and TikTok | Automatic replies to Facebook Page comments (Messenger itself is waves 43 and 44) | 1. Facebook Page comment replies<br>2. Comment to private message<br>3. TikTok, only if its rules allow it | after wave 44 |
| A34 | 158 | Own record types such as companies, orders or appointments | No company records and no custom record types you define yourself. | 1. Company records linked to contacts<br>2. Fields on companies<br>3. Own record types | - |
| A35 | 168 | Separate segments and fields per WhatsApp number | No separate field values or segments per WhatsApp number, no dependent dropdowns, no filter by number. | 1. Filter contacts by number<br>2. Dependent dropdown fields<br>3. Field values and groups per number | - |
| A36 | 169 | Two-way shop customer and segment sync | No import of past shop customers, no shop segments, and no sync of tags, consent or segments back to the shop. | 1. Import past shop customers<br>2. Bring shop groups in<br>3. Send tags and consent back to the shop | shared files |
| A37 | 97 | Move a website visitor onto WhatsApp or SMS | Write to a website visitor later, after they leave | 1. Ask for the number in the website chat<br>2. Continue the same chat on WhatsApp<br>3. Later message by SMS | SMS part after wave 41 |
| A38 | 46 | AI replies with voice, images or video | Spoken voice-note replies, voice-to-voice, and AI-made images or video in chat. | 1. AI voice-note replies<br>2. Understand voice and answer by voice<br>3. AI pictures and video | owner decides first |
| A39 | 40 | Scheduled AI assistants that watch your account and suggest actions | No scheduled AI assistants that watch the account, prepare actions for approval, send a daily briefing, check campaigns, clean segments or suggest cost savings. | 1. Daily summary for the owner<br>2. Checks with suggestions to approve<br>3. Prepared actions, done after approval | - |
| A40 | 11 | AI helper that operates the dashboard for you | No in-app assistant that carries out tasks on approval: finding contacts, bulk assign/tag/reply, ads, flagging unused flows, file import, voice commands, chat history, Hindi or Tamil. | 1. Ask and find, read only<br>2. Do one action after approval<br>3. Bulk actions and file import<br>4. Voice, Hindi and Tamil | - |
| A41 | 12 | AI predicts and flags who is likely to buy or leave | No churn risk, lifetime value, likelihood to respond, earning groups or demand spikes. | 1. Lifetime value and inactive risk by simple rules<br>2. Likely to reply<br>3. Groups and alerts from the scores | - |
| A42 | 34 | AI picks the best channel, wording and send time for each person | Choosing the best channel, wording and send time for each individual person. | 1. Best hour per person<br>2. Best channel per person<br>3. Best wording per person | after waves 40 to 44 |
| A43 | 96 | Email in the same inbox | No email inbox, Gmail or Outlook connection. | 1. Connect a shared mailbox and read mail<br>2. Reply and assign<br>3. Rules, search and reports | owner decides first |
| A44 | 223 | WhatsApp group chats in the team inbox | WhatsApp groups: read and reply in the inbox, create, members, invite links, campaigns, owner, tags, API and reports | 1. Confirm Meta allows it for our numbers<br>2. Read and reply<br>3. Create groups, members and invite links<br>4. Campaigns, API and reports | owner decides first |
| A45 | 32 | AI helps create and review your content | No post ideas, hooks, video scripts, post review or competitor analysis. | 1. Post ideas and opening lines<br>2. Review a draft post<br>3. Video scripts and competitor view | - |
| A46 | 41 | Voice, video avatar and highlight-to-ask AI on your website | Voice chat with AI on your website, talking video avatar, highlight-text-to-ask, joining meetings. | 1. Highlight text to ask<br>2. Voice chat on the website<br>3. Video avatar | owner decides first |
| A47 | 106 | Buy an Indian business number inside the product | Buy an Indian number and do the KYC inside the app | 1. Choose the provider with System D<br>2. Search and buy<br>3. KYC inside the app | with System D; owner decides first |
| A48 | 111 | Connect WhatsApp calls to an office phone system | Connect WhatsApp calls to an office phone system (SIP, Asterisk) | 1. Test one phone system with System D<br>2. Incoming calls<br>3. Outgoing calls and settings screen | with System D |
| A49 | 109 | Telegram, LINE, Viber and WeChat chats | No Telegram, LINE, Viber or WeChat chats. | 1. Telegram<br>2. LINE and Viber, if asked<br>3. WeChat, if asked | owner decides first |
| A50 | 105 | Truecaller business messaging | Truecaller messaging, campaigns and smart cards. | 1. Confirm access with Truecaller<br>2. Send messages<br>3. Campaigns and cards | owner decides first |
| A51 | 102 | Creator profile and tools for brand collaborations | No creator profile or marketplace for brand collaborations. | 1. Creator profile page<br>2. Brand requests<br>3. Marketplace | owner decides first |

## Working beside the waves chat

26 December 2026: a second chat on this laptop builds the planned waves. Agreed between both:

- One release at a time. Before a merge make the folder `%TEMP%/bodhinox-release-lock` with `mkdir`, with branch, chat and time in `owner.txt`. Remove your own only after Railway shows web and worker running. Never remove the other chat's.
- Migration dates: backlog 20270402 to 20270409, waves 20270410 and later. If a later date is merged first, the other takes new dates.
- Heavy commands of both go through `gate.cjs`. Test database ports: backlog 55433 and up, waves 55751 and up.
- `contact-erasure.ts`: the waves chat's launch fix merges before A01 part 2.
- Later the same day the waves moved to the chat "Plan all remaining waves (50–57 and 40–44)". Proposed merge order: launch fix, A01 tools, A01 delete, wave 50. After wave 50 is merged, every new API route needs an area in `src/lib/auth/route-areas.ts`.

## Skipped, waiting for the owner

Everything marked "owner decides first" above, and:

| No. | Batch | Part | Why |
|---|---|---|---|
| 236 | A03 | WhatsApp messages to staff about a new assignment | Costs per message and needs an approved template |
| 202 | A03 | Invites sent by the app to a phone number | Costs per message and needs an approved template or an SMS company |
| 249 | A04 | Turn on `message_edit` for Instagram in the Meta app settings | Only the owner can change the Meta app; without it Instagram edits do not arrive |
