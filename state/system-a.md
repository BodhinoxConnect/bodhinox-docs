# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | Pull request 278 (feat/p4-part-3-inbox, 152dc11c): review says ship, screens checked; last checks running. Also closes every window when another chat opens |
| 4. Campaigns, Templates, Automation, Instagram | Pull request 277 (feat/p4-part-4-campaigns, 7974d4a6, built on part 3): review says ship; checks and screens running |
| 5. Khaga Ads Manager | Pull request 279 (feat/p4-part-5-ads, 7b41cbf9, built on parts 3 and 4): checks and screens running; newest commit 332f3f52 still needs a guardian review |
| 6. Settings and Khaga AI | Pull request 281 (feat/p4-part-6-settings, 0ab00146): all ten review points handled, review says ship; checks running; still to be merged onto part 5 |
| 7. Analytics | Pull request 280 (feat/p4-part-7-analytics, 24bd0a23): review says ship, browser tests passed; still to be merged onto part 6 |
| 8. Online store, 18 migrations | Cut and committed on feat/p4-part-8-store (local); a second guardian is reviewing it; release needs a fresh database backup first |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Merge 278 when its checks pass, tag live-before-redesign-part-3-2026-12-24, confirm it on Railway. Then a new session goes on from part 4; it reads docs/guides/P4-RELEASE-HANDOFF.md in the main checkout first (local file, never commit). Order: 277, 279, 281, 280, then part 8. The Indian-language catch-up comes after the last part.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
