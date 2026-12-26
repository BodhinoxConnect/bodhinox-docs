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

Nothing yet.

## Left

Everything in Design.

## Decisions

None yet.

## Next step

Server part on `d/feat/ai-calling-agent-ca2`, then the voice service and the settings screen, second review, tests, push.
