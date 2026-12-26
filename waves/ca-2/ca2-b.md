# ca2-b: In-call actions

**Version:** [AI Calling Agent](../../versions/ai-calling-agent.md) | **Wave:** [CA-2](WAVE.md) | **Size:** L | **Status:** Code done, tested and pushed

## Goal

In-call actions

## Design

- **Built:** action registry `src/lib/voice/actions/*`, each a thin call to an existing function: `loadCustomerContext`, `retrieveKnowledge` (audience `customer`), `listSlots`, `bookAppointment`, `rescheduleAppointment`, `cancelAppointment`, `createTask`, `addContactTagIfAbsent`, `createDeal`, `moveDealStage`, WhatsApp send through the existing send path and its consent checks, hand-off (`pauseConversationForStaff` plus a task). Route `actions/<name>` with key `call id + step`. Booking source `voice`. Per-agent allow-list.
- **Migration:** yes (booking source CHECK, `NOT VALID`). **Switch:** `VOICE_ACTIONS_ENABLED`.
- **Tests:** same key twice books once; an action not on the agent's list is refused; an action for a contact of another workspace is refused; WhatsApp send obeys opt-out; `ai-boundaries.test.ts` still passes.
- **Done when:** tests pass and a booking made by voice shows once in Bookings.

## Done, with proof

- Server part up to ab0be8d5a, reviewed twice. Typecheck clean; 1,217 unit tests and the related database tests pass.
- Settings screen up to d33288167, reviewed. 307 related tests pass. Browser: not checked.
- Voice service up to 2533e6a2f, reviewed once; the later fixes are not reviewed. 680 tests, ruff and mypy pass in Linux.
- Live providers and real calls: not checked.
- Four small fixes in a5d634290, and CA-1 96d8cf82e (level with `main` 8da85562c) merged in 7c88880dd. On the merged code: typecheck clean, 1,559 related database tests and 2,680 unit tests pass; every message text of both sides is kept in all 17 languages.
- Pushed: 39ce223a9. Second reviews of the merge and of the last voice service fixes: nothing left that blocks.
- Full checks: typecheck and lint clean; 23,312 unit; database 6,015 passed, 1 failed (the unstable `retarget-outcomes` index test, which also fails on `main`); load 36 passed, 11 skipped; browser, 19 affected files, 73 passed, 1 of them on its second try; voice service 703. The build passes at 6 GB.

## Left

A real call and the live providers: not checked. Later, with ca2-a: two admins who save the same agent's settings at once can overwrite each other.

## Decisions

- Real phone calls get no actions until the owner decides how a call is proven while it runs: Plivo's record comes only after the end. The AI does not answer WhatsApp calls before CA-6, so today no real call can act; browser tests only simulate.
- The AI never writes into a chat that is assigned to staff.
- A task made for an unknown caller is tied to its call and goes with it (erasure and retention).
- Limits per call: 40 actions, 10 changes, 3 WhatsApp texts [assumed].

## Next step

Pull request, when GitHub is signed in. Then the owner decides how a live phone call is proven.
