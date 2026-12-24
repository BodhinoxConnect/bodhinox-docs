# Building a wave

[RULES.md](RULES.md) comes first. This page is for the computer that builds a wave.

## Order of work

1. Read the wave page and its feature pages. Check each design against the code on a fresh `origin/main`; the code wins.
2. Build the features in the order of the wave table. Run them in parallel when their files do not clash and the laptop has room: every heavy command goes through `gate.cjs`, which waits for free memory and CPU. The laptop crashed twice without it.
3. One pull request per wave. Full test suites run on GitHub, not on the laptop.
4. Review by a second worker: builder for normal parts, guardian for architecture, migrations, sign-in, payments, double sends and customer data. Fix, then recheck only the fixes.
5. Release: database backup, tag `live-before-wave-N-<date>`, merge, confirm web and worker on Railway.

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

## Files that many features change

The arrow means "merged before". Only features that are not built yet are listed.

- `src/lib/ai/auto-reply.ts`: v2.3-g → v3.4-c → v3.4-d → v3.4-e
- `src/lib/whatsapp/send-message.ts` and `src/lib/whatsapp/marketing-route.ts`: v2.3-d
- `src/lib/whatsapp/process-webhook.ts` and `inbound-actions.ts`: v2.3-d
- Flow engine (`src/lib/flows/engine.ts`, `engine/`, `types.ts`, `validate.ts`): v2.3-b → v2.3-d → v2.3-g → v3.3-a → v3.3-b
- `src/lib/channels/capabilities.ts` and `src/types/index.ts` (channel list): v2.3-f → v2.3-g
- Campaign create and send (`src/lib/broadcasts/create-campaign.ts`, `broadcast-core.ts`): v2.3-b
- Hours and routing (`src/lib/inbox/working-hours.ts`, `routing.ts`, `routing-contract.ts`, `src/lib/presence-away.ts`): v3.4-a
- Sign-in and access (`src/lib/auth/permissions.ts`, `roles.ts`, `api-context.ts`, `src/lib/api-keys/`): v2.3-c → v3.2-a → v3.2-b → v3.2-e
- Instagram account connection (`src/lib/instagram/unified-login.ts`, `connection.ts`): v3.3-c → v3.3-d
- Push and alerts (`src/lib/notifications/`): v3.4-a

## Never in the same wave

1. v3.2-a (custom roles) shares a wave with nothing.
2. v2.3-a, v2.3-f, v3.3-d and v3.4-e: each alone.
3. v2.3-d and v2.3-b; v3.3-a and v3.3-b. They change the same send path.
4. Two money features, or two sign-in features.

## Owner questions noted when these waves were planned

Answers given later may not be written here. Ask only when the wave starts.

| Wave | Question |
|---|---|
| 40 to 44 | Which plans include SMS and Messenger? Does each customer bring their own SMS provider (planned) or does Bodhinox resell? |
| 44 | RCS now, or when a customer asks? The plan says wait. |
| 50 | Lock-out support for custom roles: who may help, and how? |
| 56 | Price in credits for automatic translation |
| 57 | Which outside-CRM fields may the AI change without asking? Planned: none for money, owner and stage. |
