# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | LIVE 24 December 2026: f91b7709 (pull request 278), web and worker SUCCESS on Railway; tag live-before-redesign-part-3-2026-12-24 at 2767b133 |
| 4. Campaigns, Templates, Automation, Instagram | LIVE 24 December 2026: 3c4e9c1e (pull request 277), web and worker SUCCESS on Railway; tag live-before-redesign-part-4-2026-12-24 at f91b7709 |
| 5. Khaga Ads Manager | Merged 24 December 2026: 3b0e0d21 (pull request 279); Railway is deploying, not confirmed yet; tag live-before-redesign-part-5-2026-12-24 at 3c4e9c1e |
| 6. Settings and Khaga AI | Pull request 281 (99fd9cdd, now on top of part 5): review says ship; type check and 3,871 tests passed here; screens checked on desktop and phone; GitHub checks running |
| 7. Analytics | Pull request 280 (b9a533b2, now on top of part 6; one unsteady browser test fixed): review says ship; type check and tests passed here; screens checked on desktop and phone; GitHub checks running |
| 8. Online store, 18 migrations | feat/p4-part-8-store (local, eeb30c21, on top of part 7): type check and store tests passed; being looked at in a browser; the eight Indian languages are filled and older texts updated (eeb30c21, language tests pass; no native speaker has read them); then pull request and fresh database backup |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Confirm part 5 on Railway, then release 281, 280 and part 8, one at a time, each confirmed on Railway. The session working on this reads docs/guides/P4-RELEASE-HANDOFF.md in the main checkout (local file, never commit).

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
