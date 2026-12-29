# HT-369 · Keep saved-item limits and budget answers consistent

**Priority:** P1 · first
**Repo:** both
**Jira:** [KAN-66](https://jasonryanhello.atlassian.net/browse/KAN-66)
**Created:** 2026-12-29
**Updated:** 2026-12-29

## Goal

Homeowners can save from Ask and Budget, understand when their five places are used and reopen a calculation with every answer intact.

## Evidence and scope

The API returns counts in data.pagination. The frontend can count the current page instead and misses both quota rejection messages. Two independent count-then-save paths can admit concurrent writes. Budget status also converts zero to null and counts empty strings differently from chat.

- Backend · Controllers/savedNoteController/savedNoteController.js (19–67, 350–366), Controllers/budgetCalculation/budget_calculation.js (37–84, 210, 613, 698, 1229–1322, 1385–1414).
- Frontend · src/utils/saveGating.js, src/api/api.js, src/pages/AskAI.jsx, src/pages/budget/BudgetChat.jsx and BudgetChatViewer.jsx.
- Existing records · saved_notes and saved budget_calculations belong to the signed-in user through user_id. Preserve existing records, field names, conversation history and ownership.
- Out of scope · pricing, new tiers, changing the five-item allowance, mortgage calculations and navigation redesign.

## Dependencies

No upstream blocker. Preserve HT-349 Notebooks and Tools routes. Deliver each backend contract before switching its UI callers. Phase 3 can proceed independently of phases 1–2. Coordinate shared API edits with HT-371.

## Phases and acceptance criteria

### 1. Enforce the allowance once
- [x] Both write paths use one per-user quota service. Serialize count and write across both record types so the final slot can be consumed only once. Renaming an already saved budget consumes no slot.
- [x] Return a stable rejection code, used count and limit. Preserve existing response fields and distinguish overall usage from filtered list totals.

### 2. Share the save experience
- [x] Ask, Budget Chat and its viewer use one quota hook and response parser. Read the authoritative combined count. Avoid fetching 100 items or substituting notes alone when usage is unknown.
- [x] A rejection restores optimistic UI state and shows the same limit explanation on all three screens. Other errors remain distinguishable. Refresh usage after saves and deletions.

### 3. Preserve budget answers
- [x] One ordered registry defines the twelve keys, prompts, validators and guidance. Derive allowed updates, next question, progress and status from it.
- [x] Zero survives save, status, reopen and edit. Null, undefined and empty strings remain unanswered. Existing saved conversations reopen without rewriting history.

## Regression tests

- [x] API integration on isolated fixtures · start with two notes and two saved budgets. Race a new note against a different budget save. Exactly one succeeds, final usage is five and the other returns the quota code. Repeat with a second user to prove isolation.
- [x] At five, rename a saved budget, reject a new save, delete one item and retry successfully. Verify a failed write consumes no slot.
- [x] Frontend contract · one returned item with five total, filtered results, count unavailable, stale count followed by rejection and unrelated server failure. Exercise all three callers.
- [x] Round-trip zero debt, zero other income and zero service charges. Clear one field and check the next question, missing fields and progress agree in chat and viewer. Reject an unknown field.

## Implementation Log

### 2026-12-29
- Planning only. Review baseline frontend 9471034 and backend c70ccdb. In-memory checks reproduced the count and message mismatch. Concurrency remains a risk to test. No implementation or application tests in this ticket update.

### 2026-12-29 · Draft review
- [Backend #59](https://github.com/jasonlryan/HomeTruth-be/pull/59) at 1e57dc7 and [frontend #62](https://github.com/jasonlryan/HomeTruth-fe/pull/62) at 9930da6. Both drafted from current main after the KAN-65 merge.
- First review found repeated initial field names, cancelled edits retained by the viewer and an opportunity to avoid redundant counts. Add explicit rollback coverage, exercise old history and check the editor against the prior API. Baseline frontend lint reproduced two import-order errors in QuoteRequest.test.jsx. Move only the mock below imports to restore the gate.
- Isolated MySQL 8 authenticated route checks passed, including two users racing across item types. Initial frontend suite passed 370 tests. No investor data or demo services used.

### 2026-12-29 · Final local gate
- Backend #59 main c7dad28f56e8fb84e95742b7a1ad23db6751c6f2 to c8e5b8c500b29afd71e9bb3d7f220f49ef24721f. Frontend #62 main 6187ff59020da32e3bf5922f517e351575e83b07 to 475c52fc1d65171ea23012298649766a1415e68d. All repairs on codex/ht-369-saved-items in each repo. Rechecked both full diffs from clean main after fixes. No remaining actionable findings. Both heads pushed, mergeable and no review threads.
- Phase 1 locks the user before reads and writes, checks duplicate notes by chat_history_id and returns SAVED_ITEM_LIMIT plus used and limit. Filtered totalItems remains distinct from totalSavedItems. No migration.
- Phase 2 reads one result with authoritative pagination before each attempt, so subsequent saves and deletes are reflected without a cached count. The existing delete API returns fresh usage. No new delete UI. Shared dialog and error handling across three screens. Session allowance remains separate.
- Phase 3 derives prompts, parsing, allowed updates and progress from the ordered registry. Preserve zero and legacy transcript envelopes, clear empty answers and discard cancelled edits. No estimate formula changes.
- Backend node --test tests/*.test.js with HT369_MYSQL_PORT pointing to disposable MySQL 8 passed 328, failed 0. One unrelated KAN62_MYSQL_TEST constraint test skipped because it needs its own prepared schema. Authenticated HTTP tests covered concurrent final-slot writes by two owners, rollback after insert, duplicate and cross-user attempts, rename, filtering, delete/retry, progress and history. No live model calls.
- Frontend CI=true npm test -- --watchAll=false --maxWorkers=3 passed 370 across 63 suites. npm run lint passed with existing popup.jsx chrome warning. npm run build compiled successfully. QuoteRequest.test.jsx mock moved below imports only.
- Authenticated Playwright at 127.0.0.1:53722 used the exact feature build, real saved-note/budget routers, synthetic JWT and disposable DB, with unrelated API calls stubbed. Verified 5 of 5, three numeric zero answers, clearing one, progress changing from 25% to 17% and persisting after reload with two zeros intact. Ask and Budget Chat exercised by component tests.
- Merge backend before frontend. Integration and demo restart remain separate. Demo processes on 3000 and 8360 unchanged.

### 2026-12-29 · Ready for review
- Each PR moved from draft to ready once. Both remain open, CLEAN and MERGEABLE on the recorded heads with no submitted reviews or changes requested. GitGuardian passed on both. No GitHub Actions runs were listed. Application test evidence is local.
- Clear to merge backend then frontend. Keep the ticket open pending merge evidence. Removed the isolated browser server and temporary MySQL container. Original main listeners still active. No cutover or live demo journey testing performed.

### 2026-12-29 · Completed after main demo cutover

- Rechecked both full diffs against the same main revisions and reviewed heads. No new findings, unresolved threads or requested changes. GitGuardian passed. No independent human approval recorded. Merged [backend #59](https://github.com/jasonlryan/HomeTruth-be/pull/59) first at 63fe473a658d39c87967392f95ee1e1ae1788b41, then [frontend #62](https://github.com/jasonlryan/HomeTruth-fe/pull/62) at d1c6856800960a03f518bcff6bfb072594bbe080. Both merge trees matched the reviewed feature heads.
- Repeat checks passed. Frontend 370 tests, build and lint with the existing popup warning. Backend including launcher guards passed 335 with two opt-in skips. Reran HT-369 separately with disposable MySQL 8 and both tests passed. Only the unrelated KAN-62 prepared-schema check remains unexercised.
- Fast-forwarded both permanent demo-main checkouts and restarted the managed pair once. No dependency changes, migrations, seeds or volume replacements. Read-only schema comparison verified 81 tables, 914 columns and 27 migrations. All table counts unchanged immediately after restart.
- Live localhost:3000 Chrome checks passed. Viewing question returned HTTP 200 and a 1,189-character answer. Separate search for that question retrieved Property Search And Evaluation. Maya’s Alder Walk Control Centre showed gutter and boiler tasks, a working repair record, evidence and quote documents. Recommendations loaded with HTTP 200 and an empty list. Saved items returned HTTP 200 with zero used and limit five. Admin Brighton Data Room showed 1,000 addresses and populated rows. Maya’s survey search returned a passage and the same document was excluded for Admin.
- All four core Partner roles passed, as did the separate preview sponsor, analyst, auditor and Robin. Post-check counts changed only for guest chat sessions, guest chat claims and partner access audit events. Quota writes and budget edits were exercised on isolated data only. Local demo verified. No hosted deployment.
