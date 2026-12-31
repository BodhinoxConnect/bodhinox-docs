# Backlog: 385 features outside waves 1 to 57

**Changed by the owner, 31 December 2026:** from now on System B and System C build the backlog. System A has finished its part (A01 to A07). What is left and who builds it: **[NOT-BUILT-B-AND-C.md](NOT-BUILT-B-AND-C.md)**. System C takes over the areas of System A below. The AI Calling Agent and the phone apps are for the next version. All features with their state: [ALL-FEATURES.md](ALL-FEATURES.md).

26 December 2026. The work is shared by **area**, so the two computers do not change the same files.

| | [System A, Alpha](system-a.md) | [System B, Bravo](system-b.md) |
|---|---|---|
| Areas | Inbox and team, contacts, chatbots and flows, AI, channels and calling | Campaigns, selling and payments, Instagram, ads, forms, reports, integrations, link page, setup and billing |
| Starts with | Small features | Medium features |
| Small | 93 | 69 |
| Medium | 68 | 83 |
| Large | 29 | 25 |
| No size yet, planned with medium | 3 | 15 |
| **All** | **193** | **192** |

Why not all small on A and all medium on B: both sizes exist in every area. Both computers would then change the same inbox, flow and campaign files at the same time.

Small = a few days of one person's work, medium = 1 to 2 weeks, large = several weeks.

## Before a batch starts

1. The owner starts each batch by name, for example "start B01". Until then nothing is built. **System A:** all batches A01 to A51 are started (owner, 26 December 2026), one after the other; see [system-a.md](system-a.md).
2. **Check first.** This list comes from documents and code searches, not from the running app. Look up each feature in the code on a fresh `origin/main`. Take off what exists already.
3. Show the owner the exact list and design of the batch. Then build.
4. Make a page `backlog/<batch>.md` with goal, design, done with proof, left, decisions and next step, like a wave feature page.

## While building

1. [BUILDING.md](../BUILDING.md) and the rules in `docs/systems/RULES.md` apply: every feature behind a switch that is off, one merge at a time across all systems, backup and tag before a release.
2. **Small batch:** one branch and one pull request. **Medium:** one pull request per feature, or two that belong together. **Large:** one pull request per part.
3. Sign-in, payments and customer data: one feature per pull request, with the strictest review.
4. Update the Status column in your own system's page after each step. Finished means: pull request, commit and Railway check.

## Files that both systems need

| Files | Owner | The other system |
|---|---|---|
| Inbox screens, `src/lib/inbox/`, `src/lib/flows/`, `src/lib/ai/auto-reply.ts`, `src/lib/whatsapp/inbound-actions.ts`, contacts | A | B says so on its state page, then makes one small pull request that merges quickly |
| `src/lib/broadcasts/`, `src/lib/whatsapp/broadcast-core.ts`, `src/lib/instagram/process-webhook.ts`, shop, payments, ads, forms, reports | B | A does the same |
| `src/lib/jobs/handlers.ts`, `lanes.ts`, `queue.ts`, `data-retention.ts`, `src/types/index.ts`, `prisma/schema.prisma`, `messages/`, the tenant tests | Both | Add lines only. Bring `main` in every day. A new migration gets a later time stamp than the newest one in `main` |
| `package.json`, `package-lock.json` | Both | Only one open pull request at a time |

## Notes in the lists

- **owner decides first:** costs money, needs an outside company's approval, or changes prices or privacy. Ask before designing.
- **shared files:** touches the other system's area. Follow the table above.
- **after / check with wave N:** a paused wave changes the same thing. Waves 40 to 44 and 50 to 57 are paused and stay with System A.
- **with System C or D:** the phone apps or the calling agent already work on this.

Release freeze: 29 December 2026 to 1 January 2027. Building is allowed, going live is not.
