# Wave 57

**Status:** Live since 31 December 2026. Planned and checked against `main` (f44955fb) on 26 December 2026.

## Features

| Feature | What it is | Size | Status | Proof |
|---|---|---|---|---|
| [v3.4-e](v3.4-e.md) | The AI updates the outside CRM, with staff approval | L | Live, 31 December 2026 | [382](https://github.com/BodhinoxConnect/bodhinox_chat/pull/382), main 2510a60df, live 15:32 |

## Plan

- **Needs first:** v3.4-d merged. The legal wording approved before the switch goes on.
- **Side by side:** Alone.
- **Workers:** guardian builds the proposals, checks, write and undo, a second guardian reviews. Builder: CRM fields, decision route, log. Maker: screens and texts. Tester: tests.
- **Migration date:** 20270422, starting at 100000. Check it against `main` again before the merge.
- **Owner supplies:** A CRM test account with write access, the list of fields the AI may propose, approval of the legal wording.

**Files shared with other work:**

- Last wave: it comes after wave 56 in every shared file.

## Decisions

26 December 2026, planning:

- The AI only proposes; a person accepts. Number, money, owner and stage fields can never be changed without asking.
- HubSpot choices, Zoho dates, and choices and dates in Salesforce and LeadSquared are UNVERIFIED; they open per CRM once confirmed.

Open questions for the owner, each with a recommended answer, are in the feature pages.

## Next step

Owner, 30 December 2026: build it. It starts on the branch of the wave before it, without waiting for a merge. The older note:

Building waits for the owner's go. After wave 56 is merged: branch `a/feat/ai-crm-updates`.
