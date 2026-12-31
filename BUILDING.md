# Building a wave

[RULES.md](RULES.md) comes first. This page is for the computer that builds a wave.

## Order of work

1. Read the wave page and its feature pages. Check each design against the code on a fresh `origin/main`; the code wins.
2. Build the features in the order of the wave table. Run them in parallel when their files do not clash and the laptop has room: every heavy command goes through `gate.cjs`, which waits for free memory and CPU. The laptop crashed twice without it.
3. One pull request per wave. Full test suites run on GitHub, not on the laptop.
4. Review by a second worker: builder for normal parts, guardian for architecture, migrations, sign-in, payments, double sends and customer data (both Opus at medium effort since 31 December 2026). Fix, then recheck only the fixes.
5. Release: database backup, tag `live-before-wave-N-<date>`, merge, confirm web and worker on Railway.
   Since 26 December 2026 the owner does the merges ("do NOT merge anything into main"): open the pull request, keep it ready, write the order on the state page.

## Rules for every feature

1. Migrations only add. Wrap each one: `BEGIN; SET LOCAL lock_timeout = '5s'; ... COMMIT;`. A `CREATE INDEX CONCURRENTLY` stays alone in its file. Its stamp is later than the newest one in `main`. A changed check constraint keeps every value `main` has; add it `NOT VALID`, validate it in a second migration.
2. Every query runs inside `withTenant`. New tables have row-level security enabled and forced.
3. Queue background work before you acknowledge. Outbound sends go through `dispatchOnce`. An unclear result is shown for review and never sent again by itself.
4. No customer content, tokens or keys in logs.
5. One switch per feature, off. Add it to `docs/release/feature-flags.md` and `docs/deployment/railway.md`. Turn a worker switch on before the web one.
6. A route without sign-in needs a rate limit, a size cap and a test for both.
7. A fact marked "to confirm" keeps its code switched off until it is confirmed in the provider's own documents or a live test.
8. New English text gets every language in `messages/`.
9. No new GitHub workflow may run on a push to `main`: Railway skips deploys when one fails.
10. Nothing but launch fixes goes live from 29 December 2026 to 1 January 2027.

## Merge order for the owner

One list for both chats: [MERGE-LIST.md](MERGE-LIST.md).

## Build order and what can run side by side

Checked against `main` (f44955fb) on 26 December 2026. Merge one wave at a time, in the approved order: 50, 51, 40, 41, 42, 43, 44, 52, 53, 54, 55, 56, 57. The migration dates follow it. Building may overlap like this, two waves at most:

| Round | Build | Why it is safe, or what to watch |
|---|---|---|
| 1 | 50 and 40 | Access code and the new SMS folder. 40 merges after 51 |
| 2 | 51 and 41 | 41 starts when 40 is merged. Login codes (v2.3-c) after 50 |
| 3 | 42 and 43 | Fallback and Messenger inbox share only small lists |
| 4 | 44 | Alone: flow engine, inbound messages and AI replies. RCS (v2.3-h) is on hold |
| 5 | 52 | Alone: flow engine and Instagram connection |
| 6 | 53 and 54 | 53 merges first |
| 7 | 55 and 56 | v3.4-a before v3.4-c: both change the AI features panel |
| 8 | 57 | Alone |

If Meta approval is late, build and merge anyway with the switch off.

## Files that many features change

The arrow means "merged before". Only features that are not built yet are listed.

- Flow engine (`src/lib/flows/engine.ts`, `engine/`, `types.ts`, `validate.ts`): v2.3-b → v2.3-d → v2.3-g → v3.3-a → v3.3-b
- `src/lib/ai/auto-reply.ts`: v2.3-g → v3.4-d
- `src/lib/whatsapp/inbound-actions.ts`: v2.3-f → v2.3-g → v3.4-c → v3.4-e
- `src/lib/channels/capabilities.ts` and `src/types/index.ts` (channel list): v2.3-b → v2.3-f → v2.3-g
- Campaign create and send (`src/lib/broadcasts/create-campaign.ts`), store rules (`src/lib/commerce/event-rules.ts`): v2.3-b → v2.3-d
- Sign-in and access (`src/lib/auth/`): v3.2-a → v3.2-b → v3.2-e → v2.3-c
- Who sees which chat (`src/lib/inbox/inbox-scope.ts`): v3.2-a → v3.2-b → v2.3-f
- Routing (`src/lib/inbox/routing.ts`, `lifecycle.ts`): v2.3-f → v3.4-a
- Alerts (`src/lib/notifications/emit.ts`): v3.2-b → v3.4-a. The alert type check in the database: v3.3-d → v3.4-a
- Instagram connection (`src/lib/instagram/unified-login.ts`, `connection.ts`): v2.3-f → v3.3-c → v3.3-d
- Instagram posts (`src/lib/instagram/graph.ts`, `jobs.ts`): pull request 287 → v3.3-d → v3.3-e
- `src/lib/needs-review/review.ts`: v2.3-a → v2.3-d → v2.3-e → v3.3-d → v3.3-e
- Erasing a contact (`src/lib/privacy/contact-erasure.ts`): v3.2-e → v2.3-f → v3.4-c → v3.4-e
- CRM (`src/lib/integrations/crm/connection.ts`, `providers.ts`): v3.4-d → v3.4-e
- Every feature: `prisma/schema.prisma`, `src/lib/jobs/handlers.ts` or `queue.ts`, `messages/*.json` and the switch documents. Keep both sides in a conflict.

Open pull requests: merge 287 before waves 43, 53 and 54. 272 also changes `needs-review/review.ts` and `data-retention.ts`. 271 decides phone app features by role, so wave 50 must know it.

**System B works beside us** when the owner starts the [backlog](backlog/README.md). Some waves change files of its areas: 41 and 42 (campaigns, store rules), 43 (ads and Instagram connection), 52 to 55 (Instagram), 51 (reports, public API). Before such a wave starts, say so on the state page and agree which of the two merges first.

After wave 50, every new route in any wave needs an area in `src/lib/auth/route-areas.ts`.

**Migration dates:** wave 50 = 20270410, 51 = 0411, 40 = 0412, 41 = 0413, 42 = 0414, 43 = 0415, 44 = 0416, 52 = 0417, 53 = 0418, 54 = 0419, 55 = 0420, 56 = 0421, 57 = 0422. They only set the order. On 26 December 2026 the newest in `main` is 20270401101100, pull request 272 has 20270401101200, and System D's calling branch goes up to 20270401211100. A branch that merges after one with a later date takes a new date.

## Never in the same wave

1. v3.2-a (custom roles) shares a wave with nothing.
2. v2.3-a, v2.3-f, v3.3-d and v3.4-e: each alone.
3. v2.3-d and v2.3-b; v3.3-a and v3.3-b. They change the same send path.
4. Two money features, or two sign-in features.

## Owner questions noted when these waves were planned

Answers given later may not be written here. Ask only when the wave starts.

| Wave | Question |
|---|---|
| 40 to 44 | Which SMS provider (recommended: Exotel)? Which plans include SMS and Messenger? Does each customer bring their own SMS provider (planned) or does Bodhinox resell? |
| 44 | RCS now, or when a customer asks? The plan says wait. |
| 50 | Lock-out support for custom roles: who may help, and how? |
| 56 | Price in credits for automatic translation |
| 57 | Which outside-CRM fields may the AI change without asking? Planned: none for money, owner and stage. |
