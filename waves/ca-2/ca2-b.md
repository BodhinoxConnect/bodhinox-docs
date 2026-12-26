# ca2-b: In-call actions

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** L | **Status:** Being built

## Goal

In-call actions

## Design

- **Built:** action registry `src/lib/voice/actions/*`, each a thin call to an existing function: `loadCustomerContext`, `retrieveKnowledge` (audience `customer`), `listSlots`, `bookAppointment`, `rescheduleAppointment`, `cancelAppointment`, `createTask`, `addContactTagIfAbsent`, `createDeal`, `moveDealStage`, WhatsApp send through the existing send path and its consent checks, hand-off (`pauseConversationForStaff` plus a task). Route `actions/<name>` with key `call id + step`. Booking source `voice`. Per-agent allow-list.
- **Migration:** yes (booking source CHECK, `NOT VALID`). **Switch:** `VOICE_ACTIONS_ENABLED`.
- **Tests:** same key twice books once; an action not on the agent's list is refused; an action for a contact of another workspace is refused; WhatsApp send obeys opt-out; `ai-boundaries.test.ts` still passes.
- **Done when:** tests pass and a booking made by voice shows once in Bookings.

## Done, with proof

- Server part: 5 commits up to e3a9d16eb (local). 29 new database tests and the related ones pass. Full suite, build and browser: not checked.
- Settings screen: 7c5d2b5b7 (local). Browser: not checked.
- Second review of the server part: done; its six points are being fixed.

## Left

Review fixes, the voice service part, merge of the new CA-1, full tests, push.

## Decisions

- Real phone calls get no actions until the owner decides how a call is proven while it runs: Plivo's record comes only after the end. WhatsApp calls (CA-6) can act; browser tests only simulate.
- The AI never writes into a chat that is assigned to staff.
- A task made for an unknown caller is tied to its call and goes with it (erasure and retention).
- Limits per call: 40 actions, 10 changes, 3 WhatsApp texts [assumed].

## Next step

Server part on `d/feat/ai-calling-agent-ca2`, then the voice service and the settings screen, second review, tests, push.
