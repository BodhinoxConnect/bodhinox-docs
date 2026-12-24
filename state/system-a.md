# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | MERGED 24 December 2026: 2767b133 (pull request 276), all checks passed, screens checked on desktop and phone; tag live-before-redesign-part-2-2026-12-24 at 765fdd20. Not yet confirmed live on Railway |
| 3. Inbox, Contacts, Home | Pull request 278 (feat/p4-part-3-inbox, bc999d9e): recheck says ship, screens checked on desktop and phone, last checks running. Merge once part 2 is live. Follow-up fix ready on fix/chat-switch-windows (74baf9f7, local, worktree p4-3b-switch): pull request after 278 is merged |
| 4. Campaigns, Templates, Automation, Instagram | Pull request 277 (feat/p4-part-4-campaigns, 08bb1648): review fixes in, recheck says ship, its last three small points fixed too; checks running |
| 5. Khaga Ads Manager | Pull request 279 (feat/p4-part-5-ads, 0149784b): amount handling and picture check fixed; checks and a second look at the amounts running |
| 6. Settings and Khaga AI | Pull request 281 (feat/p4-part-6-settings, f917f7d8): guardian review says fix first (ten items, one blocks the release); being fixed. Part 8 must add back the Settings Shop group and the store-settings search entry |
| 7. Analytics | Pull request 280 (feat/p4-part-7-analytics, 24bd0a23): all eight review points handled; checks and recheck running |
| 8. Online store, 18 migrations | A guardian is cutting it on feat/p4-part-8-store (local, worktree p4-8-store) and reviewing the 18 migrations; release needs a fresh database backup first |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Confirm 2767b133 on Railway (web and worker). Then review and release parts 3, 4 and 5 from the helpers; their brief is ../p4-brief.md in the worktrees folder. Run ../p4-img.cjs in each part: it lists pictures the code uses that are missing. Texts for parts 3 to 8 are translated (../p4-i18n) and go in with ../p4-keys.cjs --write, then npm run i18n:fill -- prune.

Merge order 278, 277, then 5, 6, 7, 8. Parts 3 and 4 only clash in messages/ar, de, fr, zh. Part 7 and part 3 both change operations-panel.tsx: keep its optional days. The eight Indian languages sit at 95.25% of the daily screens (floor 95%): add translations before parts 4 to 8 merge. Nobody has taken inbox/template-picker, inbox/instagram-template-picker or appointments/reminder-template-card yet.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
