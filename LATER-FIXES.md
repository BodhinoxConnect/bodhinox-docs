# Later fixes

Small things found while building. None is urgent. Remove a line when its pull request is merged.

| Found in | What |
|---|---|
| Wave 34 | A pay-now offer stopped by our own checks is listed as unclear although it was not sent |
| Wave 34 | The campaign list has no translated text for the `cost_cap` refusal |
| Wave 38 | The Booking apps card has no edit button, so the service can only be changed through the API |
| Wave 45 | An away reply that runs very late can make a new message in the next closed period count as answered |
| Wave 45 | `e2e/tasks.spec.ts` (deal open tasks count) failed once and passed on retry |
| Wave 47 | Before `CAMPAIGN_MEDIA_PER_PERSON_ENABLED`: "Retry failed" above 1,000 people that ends on a hold leaves the campaign in sending; Resume clears it |
| Wave 47 | After an hour of throttling, pending people wait for Resume; a quiet-hours corner can give a second completion notice |
| Planning, 26 December 2026 | Instagram through a Facebook Page and Ads leads on the same Page: disconnecting one removes our app from the whole Page, so the other can stop receiving. Fixed by piece A of [v2.3-f](waves/wave-43/v2.3-f.md), which can be built early. Read in the code, not tried live |
| Planning, 26 December 2026 | Whole-word DM keywords ignore Hindi vowel signs: "दाम" also matches "दामी" (`containsWord` in `src/lib/flows/triggers.ts`). Read in the code, not tried live |
| Wave 43 review, 27 December 2026 | A contact whose website chat is newer than the WhatsApp chat gets no tag, contact event, date or schedule flow start; a manual order for that contact gets a refused payment link (`flows/engine/start.ts`, `contact-event-start.ts`, `schedule-start.ts`, `commerce/manual-orders.ts`). The same for booking reminders on Instagram (`appointments/customer-send.ts`). The contact page also calls a website chat "WhatsApp". On `main` today; read in the code, not tried live. Fix: skip website chats there |
| Wave 43 review, 27 December 2026 | Instagram: an answer given in the Instagram app can be lost when its job runs before the customer's first message, and storing it can deadlock with a contact merge or erasure (`storeEcho` in `src/lib/instagram/process-webhook.ts`). On `main` today; read in the code, not run. The same fault was proven and is being fixed for Messenger in [v2.3-f](waves/wave-43/v2.3-f.md); use that fix |
| Pull request 356, 27 December 2026 | `src/lib/commerce/catalogue/meta-sync-job.integration.test.ts:233` fails now and then by chance: it looks for "1299", which a random id can contain. Only the test is wrong; on `main` too. Search the rows without their ids |
| Join of 357 into wave 43, 27 December 2026 | A waiting STOP in a website chat that is gone is recorded as an Instagram opt-out (`recordWaitingStops` in `src/lib/inbox/message-edit.ts`: without a chat, a job without a WhatsApp number counts as Instagram). Fixed for website chat in 365 (eeaa86ef1) and for Messenger in 362 |
| Wave 43, 27 December 2026 | Messenger and Instagram: if the server stops in the middle of a send and the request is not repeated, the message row stays `sending` for ever; a sweep job should settle it from `outbound_intents`, or set it to `unknown` |
