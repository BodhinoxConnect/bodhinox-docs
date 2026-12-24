# System A

**Work:** All waves except the calling agent and the phone apps.

## Now

Releasing System B's redesign (branch `V1_UI_Change_P4`) in eight parts, one pull request each. The owner said go on 24 December 2026. Screens with sample data stay hidden.

| Part | Status |
|---|---|
| 1. Urgent fixes | LIVE: 765fdd20 (pull request 275), web and worker both SUCCESS on Railway 24 December 2026; tag live-before-redesign-part-1-2026-12-24 |
| 2. Shared look | LIVE 24 December 2026: 2767b133 (pull request 276), web and worker SUCCESS on Railway; tag live-before-redesign-part-2-2026-12-24 at 765fdd20 |
| 3. Inbox, Contacts, Home | Merged 24 December 2026: f91b7709 (pull request 278), all checks passed; Railway deploying; tag live-before-redesign-part-3-2026-12-24 at 2767b133 |
| 4. Campaigns, Templates, Automation, Instagram | Pull request 277 (7974d4a6, built on part 3): review says ship, all checks passed, screens checked; release next |
| 5. Khaga Ads Manager | Pull request 279 (feat/p4-part-5-ads, 7271123f, built on parts 3 and 4): review says ship, screens checked; checks running on the newest commit |
| 6. Settings and Khaga AI | Pull request 281 (feat/p4-part-6-settings, 0ab00146): review says ship; two browser tests being fixed (template-organise, settings-save); still to be merged onto part 5 |
| 7. Analytics | Pull request 280 (feat/p4-part-7-analytics, 24bd0a23): review says ship, all checks passed; still to be merged onto part 6 |
| 8. Online store, 18 migrations | feat/p4-part-8-store (local, 1e63aa85): reviewed, all findings fixed; still needs merging onto part 7, a look in a browser, a pull request and a fresh database backup |

The new waves (50 onwards) are still paused by the owner since 23 December 2026.

## Next step

Confirm part 3 (f91b7709) on Railway, web and worker. Then a new session goes on from part 4; it reads docs/guides/P4-RELEASE-HANDOFF.md in the main checkout first (local file, never commit). Order: 277, 279, 281, 280, then part 8. The Indian-language catch-up comes after the last part.

## To put back in later parts

- Part 3: menu link /contacts/calls. Part 7: /analytics/custom. Part 8: orders/customers, orders/abandoned, store/discounts, store/posts, store/files, and the full-window store editor in dashboard-shell.tsx.
- The trial still has the faults fixed in part 2 (menu item colours, stripBidi on notification titles, focus on touch, box outlines): keep part 2's version of the shared files.

## Waiting for the owner

Railway holds the most manual database backups it allows (10). One must be deleted by the owner, or approved for deletion, before part 8.
