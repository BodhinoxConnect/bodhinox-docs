# Rules

The only rules file for Bodhinox work, on all computers. Building a wave also needs [BUILDING.md](BUILDING.md). If another file differs, this one wins. Code and security rules stay in `CLAUDE.md` and `AGENTS.md` of `bodhinox_chat`.

## Start

1. Read your computer's page in `state/`, then the page of the wave and feature it names. Nothing else.
2. Check the page against Git: branch, last commit, pull request. If they differ, Git is right; correct the page first.
3. Build only what the owner has started. A pause in `PROJECT.md` or `state/` counts.

## While working

1. Update the feature page after every finished step: **done with proof** (commit, pull request, test result), **left**, **next step**.
2. Nothing is "done" without proof. Not checked means: write "not checked".
3. Write each owner decision under Decisions, with the date.
4. Finish a wave: put its features in `WAVE.md`, delete the feature pages, update the version page and `PROJECT.md`.
5. Edit only your own computer's state page and the waves you are building.

## Long chats

1. Stay in the same chat for a whole wave.
2. At 250,000 tokens: finish the step, save the pages, compact, read the state, wave and feature pages again, go on.
3. New chat only for a finished wave or unrelated work. `/handoff` does it.

## Models

| Work | Worker |
|---|---|
| Find files, check a status, read logs | finder |
| Small job with several steps, no coding | helper |
| Small clear coding in 1-2 files, simple tests, test data, simple test-database checks | tester |
| Medium task, small module, summary, translation | maker |
| Main coding, design, bug finding, review | builder |
| Architecture, complex work across many files, database migrations, sign-in, payments, tenancy, customer data (their tests too), or a job that failed once on builder | guardian |

Never use Fable. Sonnet (tester) runs at medium only, never for bug finding or review; if it fails once, builder takes the job. Do short work yourself: every helper start costs a full startup. Group small jobs.

## Code and release

1. Follow [team-workflow.md](https://github.com/BodhinoxConnect/bodhinox_chat/blob/main/docs/team-workflow.md) in the code repo, on every system. Start from a fresh `origin/main`: one branch and one pull request per change. Never push to `main`, never force-push. After the merge, delete the worktree and its branch: `bodhinox_chat_worktrees` is empty when nothing is being built (owner, 25 December 2026).
2. Look at open pull requests for the same files first.
3. Every new feature is behind a switch that is off.
4. Merge only when all checks are green, the review is clean, a database backup exists and a `live-before-...` tag is pushed. Then confirm on Railway that web and worker both run it.
5. Merging without asking is allowed only where the owner said so for that work. On Systems C and D the owner approves each merge.
6. Database backups (owner, 25 December 2026): Railway makes one every day and deletes it after 6 days. Before each wave or other release goes live, also take a manual one named `before-<wave or change>-<date>` and see it in the list. Then keep only the 6 newest manual backups: the owner approves deleting the oldest. Never delete one before the new one is in the list. A new branch alone needs no backup.
7. Ask first for keys, Railway, Meta or Razorpay settings, spending money, and deleting data.

## This repo

Never write here: keys, passwords, customer names or numbers, costs, or a security problem that is not fixed yet. Tell the owner those in the chat.
