# Handoff: AI Calling Agent, CA-1 to CA-8

**System:** D (Delta) | **Written:** 26 December 2026 | **Version:** [AI Calling Agent](../../versions/ai-calling-agent.md)

Part 1 is where the work stands. Part 2 is what to do first. Part 3 is the full build plan. If this page and Git differ, Git is right: correct this page first.

This repo is public. Prices, legal notes and the owner's open business questions are only on System D, in the user folder under `bodhinox-local-backups/system-d-2026-12-25/private-plans/`. Read the master plan there (`2026-12-22-ai-calling-agent-plan.md`) before building a wave. Never copy its costs or legal notes here.

---

## Part 1: Where the work stands

### Branches

| Branch | Folder | State |
|---|---|---|
| `main` | `C:\Dev\bodhinox_chat` | 41b7a43c, same as GitHub, clean |
| `d/feat/ai-calling-agent-ca1` | `C:\Dev\bodhinox_voice_menu` | CA-1 code part done. 96d8cf82e, pushed, level with `main` 8da85562c; pull request waits for the GitHub sign-in, not in `main` |
| `d/feat/voice-bakeoff-tools` | `C:\Dev\bodhinox_voice_bakeoff` | CA-0 test tools, 18f38c43. Only on System D. Tests not checked |
| `d/fix/dev-reload-loop` | none | 70903f9b, pushed, no pull request, tests not checked |
| `fix/recording-play-audit` | none | Pull request 269, open. Waits for the owner |

### Checks on CA-1

| Check | Result on 96d8cf82e |
|---|---|
| Type check, lint, production build | Passed (lint: 0 errors, 14 warnings) |
| Unit tests | 23,149: seven hit the 5-second limit on a busy laptop and passed when their four files ran again. Do not set `NODE_OPTIONS=--max-old-space-size=6144` for unit tests: it breaks a memory-limit check |
| Full database tests | 5,933 passed, 1 failed: the index check in `retarget-outcomes.integration.test.ts`, which also fails with only `main` on a used database. Load: 36 passed, 11 skipped |
| Voice service in Linux (ruff, mypy, pytest) | 604 passed on 333cde5a; `main` changed nothing there since |
| Browser tests | The 17 affected files: 62 passed, 1 on the second try. The full browser suite last ran on 0b98db91 |
| Compared with the designs, second review | Done, findings fixed |
| Pull request checks on GitHub | Not run: no pull request yet |
| A real phone call, a real storage bucket | Not checked: no accounts yet |

### What the owner has decided

- Our own engine (LiveKit and Sarvam), with Sarvam's ready-made agent as the fallback.
- Pilot languages: Hindi with Hinglish, Indian English, Telugu. Each opens only if it passes CA-0.
- Inbound calls first, outbound second.
- The CA-1 branch stays up to date with `main`, and goes into `main` only when CA-1 is completely done. The owner approves the merge.

### Waiting for the owner

1. Plivo number (business KYC), LiveKit project, Sarvam account and their keys. KYC first, because it depends on others.
2. Answers to the CA-0 and CA-1 questions (master plan, section 12.2).
3. May the eight older CA-1 copies be deleted? They are in the backup.
4. May pull request 269 be merged?
5. May the bake-off tools go on GitHub? Suggested: no, they name supplier prices.

---

## Part 2: What the new session does first

**26 December: the first session goes on with CA-2 itself, in `C:\Dev\bodhinox_voice_ca2`, because the app does not open sessions while the owner is away. Start a new session on it only when the owner says the first has stopped.**

The CA-1 code part is done. Its live part waits for the owner's accounts. Go on with CA-2.

1. Read the rules (`git show origin/main:docs/systems/RULES.md`), `state/system-d.md`, this page, then `waves/ca-2/WAVE.md` and the feature you start with. Read the master plan in the private folder.
2. CA-2 needs CA-1's code, and CA-1 is not in `main`. So the CA-2 branch `d/feat/ai-calling-agent-ca2` starts from `d/feat/ai-calling-agent-ca1`, not from `main`. This is the one exception to rule 1 in Part 3. CA-1 goes into `main` first.
3. Use your own worktree and your own test database container and port. Never work in `C:\Dev\bodhinox_voice_menu`.
4. Build ca2-a, ca2-b, ca2-c, ca2-d, ca2-e in that order. Each: build, test, second review, commit, push, update its page.
5. Where a feature needs the owner (default rule for automatic writing, native readers), build the safest choice, which is staff approve everything, and list it for the owner.
6. Do not merge into `main`, delete old copies, open accounts, set keys or spend money.

### Commands on System D

Run them in your own worktree, in Git Bash. The container name and port below belong to CA-1: use your own. Run one heavy command at a time: the laptop has 15.7 GB of memory.

```bash
export PATH="/c/Dev/bodhinox_tools/node24:$PATH" NODE_OPTIONS=--max-old-space-size=6144
npm run typecheck
npm run lint
env -u NODE_OPTIONS npm run test:unit
TEST_DB_CONTAINER=voice-merge-db TEST_DB_PORT=15451 node scripts/test-db-local.cjs run
TEST_DB_CONTAINER=voice-merge-db TEST_DB_PORT=15451 node scripts/test-db-local.cjs e2e e2e/voice-calls.spec.ts e2e/voice-transcripts.spec.ts
npm run build
```

- The database and browser tests share one database. Never run them together, and never beside the unit tests: it causes timeouts.
- Run `rm -rf .next/dev/cache` before a browser run after the dev server was restarted, or pages can reload without end.
- Docker Desktop must be started by the user, not from inside the Claude app.
- Graphify is blocked by Windows Smart App Control. Search the code normally. Do not turn the protection off.
- `gh` is not signed in. `git push` works. The user runs `gh auth login` once for pull requests.

---

## Part 3: The build plan

### Order

| Step | Wave | The customer gets | Starts when |
|---|---|---|---|
| 1 | CA-1, code part | Nothing yet: everything is behind a switch | Done, pushed, not merged |
| 2 | CA-0 bake-off | Nothing yet: voice, speed and accuracy proven | Accounts are open |
| 3 | CA-1, live part | AI answers calls on Bodhinox's own number | CA-0 passed, CA-1 merged |
| 4 | CA-2 CRM brain | Summary, fields with proof, bookings and tasks | Now, on top of the CA-1 branch |
| 5 | CA-3, inbound pilot | Own number and prepaid balance for 3 to 5 businesses | CA-2 done, billing live |
| 6 | CA-3, outbound pilot | "AI call this contact", call-back to new leads | Inbound pilot passed, legal questions answered |
| 7 | CA-4 Campaigns | AI calls to a list | Outbound pilot passed |
| 8 | CA-5 Automation | AI call in flows, sequences and the API | Outbound part of CA-3 merged; may run beside CA-4 |
| 9 | CA-6 WhatsApp calls | AI answers WhatsApp calls, live hand-off | CA-2 and the wallet done, WhatsApp calling proven live |
| 10 | CA-7 Quality | Score on every call, backups, more languages | CA-4 done |
| 11 | CA-8 Later | Not designed | Customers ask |

The CA-1 code was written before CA-0 ran. CA-0 can still change voices, speeds, or the engine behind the adapter.

**Smaller option:** stop after step 5. An AI receptionist on the business's own number is already a product to sell.

### Rules for every feature

1. Build waves in order, on a new branch `d/feat/<task>` from a fresh `origin/main`. One pull request per wave.
2. Every feature has a switch that is off. List it in `docs/release/feature-flags.md` and `docs/deployment/railway.md`.
3. New tables: `account_id`, row-level security enabled and forced, listed in the tenancy sweep test, and added to contact merge, erasure, workspace purge and retention.
4. Migrations only add, with a stamp later than the newest in `main`. Check again just before merging.
5. No call is dialled twice. An unclear result goes to a person and is never retried by itself.
6. No names, numbers, words or audio in any log.
7. Worker: guardian builds anything with a migration, sign-in, money, dialling or customer data, and a second guardian reviews it. Builder does the rest and another builder reviews.
8. Merge only with the owner's yes, a database backup and a `live-before-...` tag. No merges from 29 December 2026 to 1 January 2027.

### Corrections to the feature pages

The feature pages are older than the master plan on these points. Use these.

| Feature | Page says | Do this |
|---|---|---|
| ca2-a | Write with `fillEmptyContactField` | It opens its own transaction and has no `city`. Add a version that takes the caller's transaction |
| ca2-b | Call `createDeal` as it is | It needs a user id and skips when a deal is open. Use `resolveAuditUserId` and show "existing deal kept" |
| ca3-a | Top up through the Razorpay add-on checkout | That bills the next invoice, so it is credit. Build a one-time order and credit only from the verified captured-payment webhook |
| ca3-a | Hold through the usage ledger | Its holds end after 15 minutes. Use a `voice_wallet_holds` table, ended by settle or a sweep |
| ca3-b | No fallback named | Each line needs one (forward to a staff phone, or a message and a task) before any outside business goes live |
| ca3-e | `POST /api/v1/calls` | Taken by WhatsApp calls. Use `/api/v1/voice/calls` with scopes `voice:read` and `voice:write` |
| ca5-d | Sync fields to outside CRMs | Wave 32 already does. Add only the call log |
| ca6-a | Meta SIP mode, or our own WebRTC | Try LiveKit's WhatsApp connector first. SIP mode stops staff answering in the browser |

---

### CA-1: Call core

**Goal:** the AI answers a real call on our own number, and the call shows in the app with recording and transcript. [Wave page](WAVE.md)

| Feature | Code | Still to prove |
|---|---|---|
| [ca1-a](ca1-a.md) Voice data base | Done, pushed | Storage check on staging |
| [ca1-b](ca1-b.md) Internal voice API | Done, pushed | Live call |
| [ca1-c](ca1-c.md) Voice service | Done, pushed | 50 correct openings in a row and reply speed on a live line; backup AI model, final voices and replay test wait for CA-0 |
| [ca1-d](ca1-d.md) Line and status | Done, pushed | Ten real calls give ten rows with the right end state; Plivo call records carry the time fields we read |
| [ca1-e](ca1-e.md) Screens | Done, pushed | One Telugu and one Hindi call by the owner |

**Code part (no accounts needed):** done, except:
1. Open the pull request (needs `gh auth login` by the owner). All checks on GitHub green.
2. Ask the owner about the merge. The owner wants CA-1 completely done first, but the live part needs the code running on the server. Let the owner choose: merge with every switch off, or test on a separate deployment.

**Live part (needs the accounts).** The full 11 steps are in the master plan, section 10.1.
1. The owner sets the keys in Railway and LiveKit. Never in chat or the repo.
2. Set up the LiveKit trunk and dispatch rule. Deploy the voice service.
3. Turn it on for the internal workspace only. Test that an outside SIP call is refused.
4. Switch on the worker, then the web. Check that another workspace sees nothing new.
5. Browser test calls, then activate the line, then ten real calls with staff numbers.

**Done when:** ten calls give ten correct rows, 50 openings in a row are right, speed and interruption pass on the live line, and the owner has made one Telugu and one Hindi call.

### CA-0: Bake-off

**Goal:** prove voice, speed and accuracy on real Indian phone calls and choose the parts. [Wave page and pass marks](../ca-0/WAVE.md)

| Feature | What | Who |
|---|---|---|
| ca0-a | Accounts and one test line | Owner |
| ca0-b | 60 recorded calls with written consent, transcripts, 40 sentences per language | Owner and volunteers |
| ca0-c | Test tools. Code written, not tested | Builder |
| ca0-d | Three live agents on one script, 20 calls per language | Builder |
| ca0-e | Report: pass or fail, chosen voices | Builder, owner decides |

**Can start without accounts:** check ca0-c against its design and run its tests.

### CA-2: CRM brain

**Goal:** what the caller says becomes correct CRM data with proof, and the agent can act during the call. [Wave page](../ca-2/WAVE.md)

| Order | Feature | Main work | Migration | Switch |
|---|---|---|---|---|
| 1 | ca2-a Fields and approval | Summary and fields after the call, approve list, undo | Yes | `VOICE_CAPTURE_ENABLED` |
| 2 | ca2-b In-call actions | Booking, task, tag, deal, WhatsApp message, hand-off | Yes | `VOICE_ACTIONS_ENABLED` |
| 3 | ca2-c Prompt and memory | Spoken style, customer facts, earlier calls | No | `VOICE_AGENT_ENABLED` |
| 4 | ca2-d Languages | Numbers, dates, names, safety words in Hindi and Telugu | Yes | `VOICE_AGENT_ENABLED` |
| 5 | ca2-e Surfaces | Inbox card, timeline, events, merge, erasure, retention | Yes | `VOICE_CAPTURE_ENABLED` |

- **Never:** overwrite a different existing value, change the phone number, or keep a value whose quote is not in the transcript.
- **Only from confirmed calls:** use `src/lib/voice/confirmation.ts`.
- **Owner:** a native Hindi and a native Telugu reader; the rule for automatic writing.
- **Done when:** at least 95% of automatically written fields are right on 100 test calls, and a voice booking shows once.
- **Smaller option:** staff approve every field at first.

### CA-3: Lines, money, rules and pilots

**Goal:** real businesses use their own number and pay per minute. Built in two parts, with a pilot after each. [Wave page](../ca-3/WAVE.md)

| Part | Order | Feature | Main work | Switch |
|---|---|---|---|---|
| Inbound | 1 | ca3-a Wallet | Balance, top-up, hold, settle, caps. Ships alone | `VOICE_WALLET_ENABLED` |
| Inbound | 2 | ca3-b Lines | Plivo sub-account, KYC, number, fallback | `VOICE_LINES_ENABLED` |
| Inbound | 3 | ca3-d, first half | Do-not-call list, opt-out in the call, complaints, terms | with the lines |
| Inbound | 4 | ca3-f Pilot kit | Runbook, pilot dashboard | none |
| Outbound | 5 | ca3-c Dialling | Requests, retries, voicemail, review of unclear dials | `VOICE_OUTBOUND_ENABLED` |
| Outbound | 6 | ca3-d, second half | One gate that every dial must pass: purpose, proof, hours, caps | `VOICE_OUTBOUND_ENABLED` |
| Outbound | 7 | ca3-e Lead call-back | Web forms, Meta leads, IndiaMART, contact button | `VOICE_LEAD_CALLBACK_ENABLED` |

- **Everything here is guardian work,** except ca3-f.
- **Build 5 and 6 together.** No dial code goes live without the gate.
- **Owner:** 3 to 5 pilot businesses, price, billing live, lawyer's answers, privacy and terms pages.
- **Inbound done when:** two weeks of real calls meet the targets and our metering is within 3% of the provider bills.
- **Outbound done when:** two weeks of call-backs with no operator complaint and nobody called more often than allowed.
- **Smaller option:** set up pilot numbers by hand and skip buying numbers in the app.

### CA-4: Campaigns

**Goal:** call a list at a safe pace, in calling hours, with clear results. [Wave page](../ca-4/WAVE.md)

| Order | Feature | Main work | Migration | Switch |
|---|---|---|---|---|
| 1 | ca4-a Engine | Feeds call requests by free lines; pause, caps, fair share. It never dials by itself | Yes | `VOICE_CAMPAIGNS_ENABLED` |
| 2 | ca4-b Screens | Create, estimate, progress, export | No | same |
| 3 | ca4-c Outcome use | Filter by last outcome, WhatsApp follow-up | Small | same |
| 4 | ca4-d Promotional mode | Stays locked until the lawyer agrees | Yes | `VOICE_PROMO_CALLS_ENABLED` |

- **Advised before:** moving the app to Singapore (`docs/runbooks/region-move.md`). Owner decision.
- **Done when:** a 500-contact campaign on the internal workspace ends inside its hours and cap, with nobody dialled too often.
- **Smaller option:** segments only, no file upload.

### CA-5: Automation

**Goal:** a call is one more step in the tools customers use. [Wave page](../ca-5/WAVE.md)

| Order | Feature | Main work | Switch |
|---|---|---|---|
| 1 | ca5-b Trigger and action | "AI call finished" and "Start AI call", with a loop guard | `VOICE_AUTOMATION_ENABLED` |
| 2 | ca5-a Flow step | `ai_call` waits, branches on the outcome, has a timeout | `VOICE_FLOW_STEP_ENABLED` |
| 3 | ca5-c Sequence step | Call step and two recipes | `VOICE_AUTOMATION_ENABLED` |
| 4 | ca5-d API | Read routes and signed webhooks with ids, not words | `VOICE_API_ENABLED` |

- **Before ca5-a:** no other branch may have the flow engine open (`src/lib/flows/engine.ts`).
- **Done when:** one real flow has called, branched and sent its follow-up exactly once.
- **Smaller option:** ca5-b alone.

### CA-6: WhatsApp calls by AI, and live hand-off

**Goal:** the AI answers WhatsApp calls, and a person can take over a live call. [Wave page](../ca-6/WAVE.md)

| Order | Feature | Main work | Switch |
|---|---|---|---|
| 1 | ca6-a Proof | One real Meta call into LiveKit on a test number. Written pass or fail. May run early | none |
| 2 | ca6-b AI answers | Always, after hours, or when nobody picks up | `VOICE_WHATSAPP_AI_ENABLED` |
| 3 | ca6-c Hand-off | Staff join from the browser; phone calls can go to a staff phone | `VOICE_TRANSFER_ENABLED` |
| 4 | ca6-d Live panel | Calls in progress, "take over" | same |

- **Never** join a WhatsApp call to the phone network.
- **Do not build ca6-b beside ca2-e:** both change the call list and the timeline.
- **Owner:** a WhatsApp test number with calling on, the open Meta test calls, and a yes to sharing the Meta token with LiveKit per call.
- **Done when:** a WhatsApp call answered by the AI and handed to a person shows as one call everywhere.

### CA-7: Quality and scale

**Goal:** every call is scored, agents are tested before they go live, and a provider failure is survived. [Wave page](../ca-7/WAVE.md)

| Order | Feature | Main work | Switch |
|---|---|---|---|
| 1 | ca7-a Scores | Score on every call, Quality screen | `VOICE_QA_ENABLED` |
| 2 | ca7-c Backups | Automatic switch to backup speech providers, alerts | none |
| 3 | ca7-b Test calls | Scripted callers; a pass is needed to publish an agent | `VOICE_SIMULATION_ENABLED` |
| 4 | ca7-d Analytics | Connect rate, outcomes, delay | `VOICE_QA_ENABLED` |
| 5 | ca7-g Live transcript | Words on screen during the call | `VOICE_LIVE_TRANSCRIPT_ENABLED` |
| 6 | ca7-e A/B test | Voice, opening, prompt | `VOICE_AB_ENABLED` |
| 7 | ca7-f Languages | Tamil and Kannada first, then the others, one at a time | per language |

- **Done when:** every call of the last week has a score, no agent goes live without a passed test, and one forced provider failure is survived.
- **Smaller option:** ca7-a and ca7-c first, the rest when customers ask.

### CA-8: Later

Voice cloning with written consent, regulated businesses, reseller mode, supervisor listen-in, payment link in a call. Not designed. Build only when customers ask.

---

### What may run at the same time

| Together | Safe? |
|---|---|
| CA-0 with the CA-1 code part | Yes |
| ca6-a proof with CA-1 or CA-2 | Yes |
| ca3-a wallet with CA-2 | Yes, if no other money branch is open |
| CA-4 with CA-5 | With care: shared types, messages and call request states |
| CA-5 with CA-6 | Yes |
| ca2-e with ca6-b | No |
| Two money features, or two features that send or dial | No |

### Text to start a new session

> /system d
> Read `waves/ca-1/HANDOFF.md` in the bodhinox-docs folder and follow Part 2. Go on with the first CA-2 feature that is not done. Do not merge anything into `main`.
