# Before wave 1: the V1 base

**Status:** Finished

The base app: sign-in and workspaces, shared inbox, contacts, WhatsApp and Instagram connection, templates and campaigns, flows and automations, AI answers, deals, appointments, billing and the redesign. The full list of what the app does is in the code repo: `docs/architecture/bodhinox-functionality.md`.

| Date | Pull request | What |
|---|---|---|
| 2026-12-14 | [#192](https://github.com/BodhinoxConnect/bodhinox_chat/pull/192) | fix(whatsapp): keep phone numbers out of send logs |
| 2026-12-14 | [#191](https://github.com/BodhinoxConnect/bodhinox_chat/pull/191) | feat(whatsapp): readiness for WhatsApp usernames (batch 9) |
| 2026-12-14 | [#189](https://github.com/BodhinoxConnect/bodhinox_chat/pull/189) | feat(whatsapp): message costs from Meta per workspace (Tech Provider batch 8) |
| 2026-12-14 | [#187](https://github.com/BodhinoxConnect/bodhinox_chat/pull/187) | Merge origin/main (#187 operator console) into feat/wa-tp-8-message-costs |
| 2026-12-14 | [#187](https://github.com/BodhinoxConnect/bodhinox_chat/pull/187) | feat(platform): WhatsApp operator console for the Tech Provider (batch 6) |
| 2026-12-14 | [#190](https://github.com/BodhinoxConnect/bodhinox_chat/pull/190) | Merge origin/main (#190 clean exit) into feat/wa-tp-8-message-costs |
| 2026-12-14 | [#190](https://github.com/BodhinoxConnect/bodhinox_chat/pull/190) | Merge origin/main (#190) into feat/wa-tp-6-operator-console |
| 2026-12-14 | [#190](https://github.com/BodhinoxConnect/bodhinox_chat/pull/190) | feat(whatsapp): clean exit - unsubscribe, release number, reconnect needed (batch 4) |
| 2026-12-14 | [#188](https://github.com/BodhinoxConnect/bodhinox_chat/pull/188) | Merge origin/main (#188) into feat/wa-tp-6-operator-console |
| 2026-12-14 | [#188](https://github.com/BodhinoxConnect/bodhinox_chat/pull/188) | Merge origin/main (#188 coexistence) into feat/wa-tp-8-message-costs |
| 2026-12-14 | [#188](https://github.com/BodhinoxConnect/bodhinox_chat/pull/188) | Keeps both: coexistence fields and status alongside needs_reconnect; migrations stay after |
| 2026-12-14 | [#188](https://github.com/BodhinoxConnect/bodhinox_chat/pull/188) | feat(whatsapp): WhatsApp Business app coexistence, switched off (batch 7) |
| 2026-12-14 | [#186](https://github.com/BodhinoxConnect/bodhinox_chat/pull/186) | The WhatsApp numbers definer now prefers whatsapp_config.onboarded_via for |
| 2026-12-14 | [#186](https://github.com/BodhinoxConnect/bodhinox_chat/pull/186) | Keeps both: onboarded_via='embedded_signup' and the finish-setup checklist |
| 2026-12-14 | [#186](https://github.com/BodhinoxConnect/bodhinox_chat/pull/186) | feat(whatsapp): customer-ready onboarding after Embedded Signup (batch 3) |
| 2026-12-14 | [#184](https://github.com/BodhinoxConnect/bodhinox_chat/pull/184) | feat(whatsapp): send safely at volume (batch 5) |
| 2026-12-14 | [#185](https://github.com/BodhinoxConnect/bodhinox_chat/pull/185) | feat(whatsapp): webhook safety - unroutable events, one WABA per workspace, WABA-level fields |
| 2026-12-13 | [#183](https://github.com/BodhinoxConnect/bodhinox_chat/pull/183) | feat(whatsapp): Embedded Signup switch-on prep (verify token, Graph v27, audit) |
| 2026-12-09 | [#182](https://github.com/BodhinoxConnect/bodhinox_chat/pull/182) | Fix Dependabot security alerts (cross-spawn, minimatch, hono) |
| 2026-12-09 | [#181](https://github.com/BodhinoxConnect/bodhinox_chat/pull/181) | Work as the bodhinoxtech company account |
| 2026-12-09 | [#180](https://github.com/BodhinoxConnect/bodhinox_chat/pull/180) | docs: repository moved to the BodhinoxConnect organization |
| 2026-12-09 | [#179](https://github.com/BodhinoxConnect/bodhinox_chat/pull/179) | feat(flows): Rules into Flows triggers in the flow builder (V1 P3 row 10c) |
| 2026-12-09 | [#178](https://github.com/BodhinoxConnect/bodhinox_chat/pull/178) | V1 P3 row 10b: Rules into Flows screens and Copy to a flow |
| 2026-12-09 | [#177](https://github.com/BodhinoxConnect/bodhinox_chat/pull/177) | feat(flows): Rules into Flows engine half (V1 P3 row 10a) |
| 2026-12-08 | [#176](https://github.com/BodhinoxConnect/bodhinox_chat/pull/176) | feat(flows): AI step saves to fields on both channels; Start with AI chat follow-ups (V1 P3 row 8) |
| 2026-12-08 | [#174](https://github.com/BodhinoxConnect/bodhinox_chat/pull/174) | feat(flows): step metrics drill-down and stopped counts (V1 P3 row 9) |
| 2026-12-08 | [#175](https://github.com/BodhinoxConnect/bodhinox_chat/pull/175) | feat(flows): V1 P3 row 1b - flow editor redesign |
| 2026-12-08 | [#173](https://github.com/BodhinoxConnect/bodhinox_chat/pull/173) | feat(flows): Date answer for Ask question steps (V1 P3 row 11) |
| 2026-12-08 | [#172](https://github.com/BodhinoxConnect/bodhinox_chat/pull/172) | feat(flows): answer expiry on Ask Question steps (V1 P3 row 7) |
| 2026-12-08 | [#171](https://github.com/BodhinoxConnect/bodhinox_chat/pull/171) | feat(platform): live support tickets and Support team in /platform/tickets (A2) |
| 2026-12-08 | [#170](https://github.com/BodhinoxConnect/bodhinox_chat/pull/170) | feat(flows): Stage 5 logic steps on WhatsApp flows (V1 P3 row 6) |
| 2026-12-08 | [#169](https://github.com/BodhinoxConnect/bodhinox_chat/pull/169) | Khaga Support: test case id on bug notes for internal testing workspaces (A1) |
| 2026-12-08 | [#168](https://github.com/BodhinoxConnect/bodhinox_chat/pull/168) | feat(flows): template trigger override and WhatsApp default reply (V1 P3 row 4) |
| 2026-12-08 | [#167](https://github.com/BodhinoxConnect/bodhinox_chat/pull/167) | test(flows): End step check for every step type (P3 row 5) |
| 2026-12-08 | [#163](https://github.com/BodhinoxConnect/bodhinox_chat/pull/163) | feat(automation): V1 P3 row 1a - Automation section, lists, Basic, Keywords, Guided setup (design only) |
| 2026-12-08 | [#166](https://github.com/BodhinoxConnect/bodhinox_chat/pull/166) | feat(flows): copy a flow to the other channel (P3 row 3) |
| 2026-12-08 | [#165](https://github.com/BodhinoxConnect/bodhinox_chat/pull/165) | Khaga Support: organised Messages and the /support page |
| 2026-12-08 | [#164](https://github.com/BodhinoxConnect/bodhinox_chat/pull/164) | fix(support): shorter "Annotate this page" flow - movable bar, Bug/Feature/Question, send notes in two taps |
| 2026-12-08 | [#162](https://github.com/BodhinoxConnect/bodhinox_chat/pull/162) | feat(ai): Khaga flow generator builds Instagram drafts (P3 row 12) |
| 2026-12-08 | [#160](https://github.com/BodhinoxConnect/bodhinox_chat/pull/160) | feat(instagram): guided setup link follow-up reminder (V1 P3 row 13) |
| 2026-12-08 | [#161](https://github.com/BodhinoxConnect/bodhinox_chat/pull/161) | feat(support): Khaga flies to the corner when Support opens (V1 P3 launcher follow-up, design only) |
| 2026-12-07 | [#158](https://github.com/BodhinoxConnect/bodhinox_chat/pull/158) | feat(inbox): quick-chat strip — 5 per page, member's mode, pins first |
| 2026-12-07 | [#153](https://github.com/BodhinoxConnect/bodhinox_chat/pull/153) | docs(v1-ui): P3 gap report (Automation), refreshed against P3 head 2811375b |
| 2026-12-07 | [#159](https://github.com/BodhinoxConnect/bodhinox_chat/pull/159) | fix(broadcasts): show WhatsApp campaign messages in the customer's Inbox thread |
| 2026-12-07 | [#157](https://github.com/BodhinoxConnect/bodhinox_chat/pull/157) | Inbox: Khaga's summary shows full width below the conversation |
| 2026-12-07 | [#156](https://github.com/BodhinoxConnect/bodhinox_chat/pull/156) | Instagram chats: retry the profile read instead of showing Unknown |
| 2026-12-07 | [#155](https://github.com/BodhinoxConnect/bodhinox_chat/pull/155) | Khaga Support: exact location, error codes and a short report on every page note |
| 2026-12-07 | [#154](https://github.com/BodhinoxConnect/bodhinox_chat/pull/154) | fix(support): page-note screenshots show the pinned element inside redacted regions |
| 2026-12-07 | [#152](https://github.com/BodhinoxConnect/bodhinox_chat/pull/152) | feat: Khaga Support link to the SOP app and Customer tickets console (V1 P2, C3) |
| 2026-12-07 | [#151](https://github.com/BodhinoxConnect/bodhinox_chat/pull/151) | feat(support): Khaga Support panel UI (V1 P2 C2, depends on #150) |
| 2026-12-07 | [#150](https://github.com/BodhinoxConnect/bodhinox_chat/pull/150) | feat(support): Khaga Support backend behind KHAGA_SUPPORT_ENABLED (V1 P2 C1) |
| 2026-12-07 | [#148](https://github.com/BodhinoxConnect/bodhinox_chat/pull/148) | docs(v1-ui): P2 gap report (Khaga Support) |
| 2026-12-07 | [#149](https://github.com/BodhinoxConnect/bodhinox_chat/pull/149) | docs(v1-ui): close out P1 |
| 2026-12-07 | [#147](https://github.com/BodhinoxConnect/bodhinox_chat/pull/147) | V1 UI P1.7: Settings, Khaga AI and channel pages |
| 2026-12-07 | [#146](https://github.com/BodhinoxConnect/bodhinox_chat/pull/146) | V1 UI P1.3: Contacts Lists/Tags tabs, filter builder, per-member columns, lead form |
| 2026-12-07 | [#145](https://github.com/BodhinoxConnect/bodhinox_chat/pull/145) | V1 UI P1.6: Ads setup checklist, Forms tab, accordion ad builder, product chat preview |
| 2026-12-07 | [#144](https://github.com/BodhinoxConnect/bodhinox_chat/pull/144) | V1 UI P1.4: Home with WhatsApp health strip, channel checklist and template row |
| 2026-12-07 | [#143](https://github.com/BodhinoxConnect/bodhinox_chat/pull/143) | V1 UI P1.2: inbox screens wired to server pins, Away-aware auto-assign |
| 2026-12-07 | [#142](https://github.com/BodhinoxConnect/bodhinox_chat/pull/142) | V1 UI P1.5: campaigns and templates screens |
| 2026-12-07 | [#137](https://github.com/BodhinoxConnect/bodhinox_chat/pull/137) | feat(v1-ui): P1.1 shell, UI kit and per-member Away switch |
| 2026-12-07 | [#138](https://github.com/BodhinoxConnect/bodhinox_chat/pull/138) | feat(v1-ui): P1.3 contacts backend — table columns saved per member |
| 2026-12-07 | [#140](https://github.com/BodhinoxConnect/bodhinox_chat/pull/140) | feat(v1-ui): P1.2 inbox backend — delivery times, pinned chats per member, admin-only label delete |
| 2026-12-07 | [#139](https://github.com/BodhinoxConnect/bodhinox_chat/pull/139) | chore(dev): P1.8 local-only demo data seeder |
| 2026-12-07 | [#136](https://github.com/BodhinoxConnect/bodhinox_chat/pull/136) | docs(v1-ui): P1 gap report |
| 2026-12-06 | [#135](https://github.com/BodhinoxConnect/bodhinox_chat/pull/135) | Instagram AI Phase 3: quick replies under AI answers, and a typing indicator |
| 2026-12-06 | [#134](https://github.com/BodhinoxConnect/bodhinox_chat/pull/134) | Instagram AI parity: answer story replies, pause after a reply from the Instagram app |
| 2026-12-06 | [#133](https://github.com/BodhinoxConnect/bodhinox_chat/pull/133) | feat(ai): Instagram AI reliability (Phase 1) |
| 2026-12-06 | [#131](https://github.com/BodhinoxConnect/bodhinox_chat/pull/131) | Managed AI PR 8: true hybrid knowledge search (reciprocal rank fusion) |
| 2026-12-06 | [#130](https://github.com/BodhinoxConnect/bodhinox_chat/pull/130) | Managed AI PR 5: Bodhinox AI by default, optional own key, Setup redesign |
| 2026-12-06 | [#132](https://github.com/BodhinoxConnect/bodhinox_chat/pull/132) | test: keep two date-range tests correct after midnight IST |
| 2026-12-05 | [#129](https://github.com/BodhinoxConnect/bodhinox_chat/pull/129) | AI tabs and where the AI answers (managed AI PR 9) |
| 2026-12-05 | [#128](https://github.com/BodhinoxConnect/bodhinox_chat/pull/128) | Managed AI PR 4: knowledge embeddings on the platform key |
| 2026-12-05 | [#127](https://github.com/BodhinoxConnect/bodhinox_chat/pull/127) | Platform console: AI usage and cost, prices and daily cost alert (managed AI PR 6) |
| 2026-12-05 | [#126](https://github.com/BodhinoxConnect/bodhinox_chat/pull/126) | AI knowledge limits per plan: sources, file size, context budget |
| 2026-12-05 | [#125](https://github.com/BodhinoxConnect/bodhinox_chat/pull/125) | feat(ai): AI usage cost accounting and the Usage view (managed AI PR 2) |
| 2026-12-05 | [#124](https://github.com/BodhinoxConnect/bodhinox_chat/pull/124) | feat(platform): platform AI keys and models (managed AI PR 3) |
| 2026-12-05 | [#123](https://github.com/BodhinoxConnect/bodhinox_chat/pull/123) | AI: OpenRouter paid model picker, three confidence choices, skip rows when AI is off |
| 2026-12-05 | [#122](https://github.com/BodhinoxConnect/bodhinox_chat/pull/122) | feat(channels): connect choosers for Instagram and WhatsApp, and an honest no-Page check |
| 2026-12-05 | [#121](https://github.com/BodhinoxConnect/bodhinox_chat/pull/121) | fix(instagram): log each Unified Login outcome with its step and Meta error ids |
| 2026-12-05 | [#120](https://github.com/BodhinoxConnect/bodhinox_chat/pull/120) | fix: three audit leftovers (audit column, reschedule on locked plans, console flow count) |
| 2026-12-05 | [#118](https://github.com/BodhinoxConnect/bodhinox_chat/pull/118) | Usage alerts at 80% and 100% of a limit, and platform announcements |
| 2026-12-05 | [#119](https://github.com/BodhinoxConnect/bodhinox_chat/pull/119) | Console features: revenue, trial extension, notes, health headline, CSV export |
| 2026-12-05 | [#115](https://github.com/BodhinoxConnect/bodhinox_chat/pull/115) | Console reliability: queued downgrade clean-up, lossless paging, safer manual changes |
| 2026-12-05 | [#117](https://github.com/BodhinoxConnect/bodhinox_chat/pull/117) | Plan locks: keep existing bookings and orders reachable, stop locked background work |
| 2026-12-05 | [#116](https://github.com/BodhinoxConnect/bodhinox_chat/pull/116) | Console polish: step-up dialog, rupee amounts, readable units and statuses, narrow screens |
| 2026-12-04 | [#114](https://github.com/BodhinoxConnect/bodhinox_chat/pull/114) | Super admin console: owners view, workspace tabs, feature lock and unlock |
| 2026-12-04 | [#113](https://github.com/BodhinoxConnect/bodhinox_chat/pull/113) | Plan feature locks: seven new switches, new plan versions, upgrade prompts |
| 2026-12-04 | [#111](https://github.com/BodhinoxConnect/bodhinox_chat/pull/111) | Platform console data: owners, workspace channels, activity and team |
| 2026-12-04 | [#112](https://github.com/BodhinoxConnect/bodhinox_chat/pull/112) | Per-workspace entitlement overrides for platform super admins |
| 2026-12-04 | [#108](https://github.com/BodhinoxConnect/bodhinox_chat/pull/108) | feat(billing): 7-day trial, 14 days with a payment method |
| 2026-12-04 | [#110](https://github.com/BodhinoxConnect/bodhinox_chat/pull/110) | fix(ai): enforce the knowledge base size limit during crawls and free space on delete |
| 2026-12-04 | [#109](https://github.com/BodhinoxConnect/bodhinox_chat/pull/109) | fix: workspace time zone on public shop pages and commerce date fields |
| 2026-12-04 | [#107](https://github.com/BodhinoxConnect/bodhinox_chat/pull/107) | fix: close per-channel team access gaps (notifications, media, API keys, routing) |
| 2026-12-04 | [#106](https://github.com/BodhinoxConnect/bodhinox_chat/pull/106) | feat(billing): AI credits with quarter-credit helpers, 90-day packs, knowledge base size limit |
| 2026-12-04 | [#105](https://github.com/BodhinoxConnect/bodhinox_chat/pull/105) | feat: per-channel team access (limit an agent to chosen numbers and Instagram accounts) |
| 2026-12-04 | [#104](https://github.com/BodhinoxConnect/bodhinox_chat/pull/104) | feat(billing): recurring add-ons that renew with the subscription |
| 2026-12-04 | [#103](https://github.com/BodhinoxConnect/bodhinox_chat/pull/103) | feat: workspace time zone on the remaining dashboard dates and exports |
| 2026-12-04 | [#102](https://github.com/BodhinoxConnect/bodhinox_chat/pull/102) | feat(billing): 14-day no-card Growth trial, quarterly billing, 80% limit warnings |
| 2026-12-04 | [#101](https://github.com/BodhinoxConnect/bodhinox_chat/pull/101) | feat: workspace time zone, India time by default |
| 2026-12-04 | [#100](https://github.com/BodhinoxConnect/bodhinox_chat/pull/100) | feat(billing): plan catalogue matches the pricing page (Starter, Growth, Scale limits and add-ons) |
| 2026-12-04 | [#99](https://github.com/BodhinoxConnect/bodhinox_chat/pull/99) | feat: multi-account batch 2 (templates per number, Instagram account filters, default reply per account) |
| 2026-12-04 | [#98](https://github.com/BodhinoxConnect/bodhinox_chat/pull/98) | feat: workspace switcher and All workspaces page |
| 2026-12-04 | [#97](https://github.com/BodhinoxConnect/bodhinox_chat/pull/97) | feat: multi-account inbox (Instagram account filter, badges, send-from number) |
| 2026-12-03 | [#96](https://github.com/BodhinoxConnect/bodhinox_chat/pull/96) | feat(instagram, inbox): start flows on every comment; resume automation later from the chat |
| 2026-12-03 | [#95](https://github.com/BodhinoxConnect/bodhinox_chat/pull/95) | fix(instagram): join a Unified Login commenter to their DM identity |
| 2026-12-03 | [#93](https://github.com/BodhinoxConnect/bodhinox_chat/pull/93) | docs: rules for Claude Code when working from two computers |
| 2026-12-03 | [#92](https://github.com/BodhinoxConnect/bodhinox_chat/pull/92) | docs: add two-computer sync and pull request workflow |
| 2026-12-03 | [#91](https://github.com/BodhinoxConnect/bodhinox_chat/pull/91) | fix(inbox): an Instagram send no longer shows two bubbles while sending |
| 2026-12-03 | [#90](https://github.com/BodhinoxConnect/bodhinox_chat/pull/90) | fix(instagram): subscribe linked Page on Unified connect; inbox echo and focus ring |
| 2026-12-02 | [#89](https://github.com/BodhinoxConnect/bodhinox_chat/pull/89) | feat(instagram): connect through Instagram API with Unified Login |
| 2026-11-22 | [#73](https://github.com/BodhinoxConnect/bodhinox_chat/pull/73) | Inbox: header chips never cut in half |
| 2026-11-21 | [#72](https://github.com/BodhinoxConnect/bodhinox_chat/pull/72) | Inbox layout: open-chats strip in the header, taller message area |
| 2026-11-21 | [#71](https://github.com/BodhinoxConnect/bodhinox_chat/pull/71) | Remove captured third-party app files from docs/research |
| 2026-11-21 | [#70](https://github.com/BodhinoxConnect/bodhinox_chat/pull/70) | Tiny leftovers: ads level switch, holiday sheet, four embedded settings panels, Live / Being deleted wording |
| 2026-11-21 | [#69](https://github.com/BodhinoxConnect/bodhinox_chat/pull/69) | Leads list: placeholder rows on first load (and deploy the polish) |
| 2026-11-21 | [#68](https://github.com/BodhinoxConnect/bodhinox_chat/pull/68) | Release note for the post-batch-7 polish (and deploy #67) |
| 2026-11-21 | [#67](https://github.com/BodhinoxConnect/bodhinox_chat/pull/67) | Polish: phone lists for orders, ads and leads; wide forms as sheets; grouped Bookings lists; settings forms as rows |
| 2026-11-21 | [#66](https://github.com/BodhinoxConnect/bodhinox_chat/pull/66) | Visual pass: 44px touch targets in shared controls on phones |
| 2026-11-21 | [#65](https://github.com/BodhinoxConnect/bodhinox_chat/pull/65) | Batch 7 follow-ups: order sheets, five catalogue tabs, grouped settings, 44px fields, dead code |
| 2026-11-21 | [#64](https://github.com/BodhinoxConnect/bodhinox_chat/pull/64) | Fix appointment prices 100x off in PKR, IDR, HUF, COP, IQD and 12 more currencies |
| 2026-11-21 | [#63](https://github.com/BodhinoxConnect/bodhinox_chat/pull/63) | Fix flaky contact merge test that blocked the batch 7 deploy |
| 2026-11-21 | [#62](https://github.com/BodhinoxConnect/bodhinox_chat/pull/62) | Batch 7: remaining features, design standard everywhere, dead code removal, speed pass |
| 2026-11-21 | [#61](https://github.com/BodhinoxConnect/bodhinox_chat/pull/61) | feat(store): batch 6 - themed checkout, slugs and SEO, real templates, fonts and home sections, cached and paged shop (standardisation) |
| 2026-11-21 | [#60](https://github.com/BodhinoxConnect/bodhinox_chat/pull/60) | Batch 5 hotfix: worker slots fit a small DB pool; clean-up steps run on their own |
| 2026-11-21 | [#59](https://github.com/BodhinoxConnect/bodhinox_chat/pull/59) | Batch 5: architecture core - event feed, triggers, shared actions, worker lanes, needs review, shared limits and live updates |
| 2026-11-20 | [#58](https://github.com/BodhinoxConnect/bodhinox_chat/pull/58) | Standardisation batch 4: daily use |
| 2026-11-10 | [#14](https://github.com/BodhinoxConnect/bodhinox_chat/pull/14) | Fix audit findings and Meta Tech Provider gaps |
