# System A, Alpha

**Work:** All waves except the calling agent and the phone apps.

## Now

26 December 2026: all remaining waves are planned, and nothing is being built. The 13 wave pages (50, 51, 40 to 44, 52 to 57) and their 21 feature pages are checked against `main` at f44955fb. Order, what can run side by side, shared files and new migration dates: [BUILDING.md](../BUILDING.md). RCS (v2.3-h) is planned but on hold. The new waves are still paused by the owner since 23 December 2026.

### Finished before: the redesign

DONE 25 December 2026: System B's redesign (branch `V1_UI_Change_P4`) is live in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | LIVE 24 December 2026: f91b7709 (pull request 278), web and worker SUCCESS on Railway; tag live-before-redesign-part-3-2026-12-24 at 2767b133 |
| 4. Campaigns, Templates, Automation, Instagram | LIVE 24 December 2026: 3c4e9c1e (pull request 277), web and worker SUCCESS on Railway; tag live-before-redesign-part-4-2026-12-24 at f91b7709 |
| 5. Khaga Ads Manager | LIVE: 3b0e0d21 (pull request 279), web and worker both SUCCESS on Railway 25 December 2026; tag live-before-redesign-part-5-2026-12-24 |
| 6. Settings and Khaga AI | LIVE 0b1c5acf (pull request 281) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-6-2026-12-25 |
| 7. Analytics | LIVE fc3f4ee8 (pull request 280) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-7-2026-12-25 |
| 8. Online store, 18 migrations | LIVE b7e5b087 (pull request 282) 25 December 2026, migrate job, web and worker SUCCESS; released without a new database backup by the owner's decision; tag live-before-redesign-part-8-2026-12-25 |
| Remaining items | LIVE 253c2e52 (pull request 284) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-missed-items-2026-12-25. Settings > Shop, Campaigns > Add campaign, date buttons in five booking flows, size and colour change, translations. Looked at live: old store settings link, Add campaign menu, chat link with the workspace's own number. Not checked live: size and colour change (no published demo shop), date buttons |

Rules for all systems are in `main` since 25 December 2026: `docs/systems/` (pull request 285, 4d2a23ed, documents only). Daily sync steps for work in progress: `docs/systems/SYNC.md`, "In the middle of work" (pull request 286, f44955fb). Next for Bravo, Charlie and Delta: `docs/systems/SYNC.md` steps 1 to 6 on each laptop.

## Next step

**Building now (owner, 26 December 2026: "Build all 10"):** batch A01, ten everyday chat tools. State and exact next step: [backlog/A01.md](../backlog/A01.md). After it, all other batches in order (owner, same day): [backlog/system-a.md](../backlog/system-a.md).

The redesign is finished; nothing is being built. The owner chooses what starts first:

1. **The planned waves:** wave 50 ([v3.2-a](../waves/wave-50/v3.2-a.md)), with wave 40 beside it.
2. **The backlog:** the small backlog features, batch A01 in [backlog/system-a.md](../backlog/system-a.md) (193 features in batches A01 to A51). System B has the other areas; split and rules: [backlog/README.md](../backlog/README.md).

The store builder is complete in main; it opens only after a shop address is saved. Not checked live: a published shop and checkout, online payment, buyer sign-in.

## Waiting for the owner

- When to start the paused waves (wave 50 first). The backlog is chosen and being built.
- SMS provider and DLT registration (wave 40). Meta App Review for Messenger (wave 43) and for Instagram publishing (wave 54): both can start now.
- The open questions in the feature pages. Each has a recommended answer.
- A native speaker should read the new translations. (25 December 2026, later the same day: daily Railway backup is on, and only the 6 newest manual backups are kept. See RULES.md.)
