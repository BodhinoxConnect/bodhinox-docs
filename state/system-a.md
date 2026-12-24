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
| 5. Khaga Ads Manager | LIVE: 3b0e0d21 (pull request 279), web and worker both SUCCESS on Railway 25 December 2026; tag live-before-redesign-part-5-2026-12-24 |
| 6. Settings and Khaga AI | LIVE 0b1c5acf (pull request 281) 25 December 2026, web and worker SUCCESS in Railway; tag live-before-redesign-part-6-2026-12-25 |
| 7. Analytics | MERGED fc3f4ee8 (pull request 280) 25 December 2026, all checks green; waiting for Railway; tag live-before-redesign-part-7-2026-12-25 |
| 8. Online store, 18 migrations | Pull request 282 (e2497974, on top of part 7): reviewed; store screens looked at in a browser on desktop and phone, seven small faults fixed; eight Indian languages filled and brought up to date (no native speaker has read them); GitHub checks running; needs a fresh database backup before the merge |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Confirm part 7 on Railway, then release part 8 (after a fresh database backup; the owner keeps all old backups, so waiting for the owner to agree to daily automatic ones) and confirm it on Railway. The session working on this reads docs/guides/P4-RELEASE-HANDOFF.md in the main checkout (local file, never commit).

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
