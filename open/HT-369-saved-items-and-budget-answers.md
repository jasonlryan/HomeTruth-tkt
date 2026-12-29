# HT-369 · Keep saved-item limits and budget answers consistent

**Priority:** P1 · first
**Repo:** both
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
- [ ] Both write paths use one per-user quota service. Serialize count and write across both record types so the final slot can be consumed only once. Renaming an already saved budget consumes no slot.
- [ ] Return a stable rejection code, used count and limit. Preserve existing response fields and distinguish overall usage from filtered list totals.

### 2. Share the save experience
- [ ] Ask, Budget Chat and its viewer use one quota hook and response parser. Read the authoritative combined count. Avoid fetching 100 items or substituting notes alone when usage is unknown.
- [ ] A rejection restores optimistic UI state and shows the same limit explanation on all three screens. Other errors remain distinguishable. Refresh usage after saves and deletions.

### 3. Preserve budget answers
- [ ] One ordered registry defines the twelve keys, prompts, validators and guidance. Derive allowed updates, next question, progress and status from it.
- [ ] Zero survives save, status, reopen and edit. Null, undefined and empty strings remain unanswered. Existing saved conversations reopen without rewriting history.

## Regression tests

- [ ] API integration on isolated fixtures · start with two notes and two saved budgets. Race a new note against a different budget save. Exactly one succeeds, final usage is five and the other returns the quota code. Repeat with a second user to prove isolation.
- [ ] At five, rename a saved budget, reject a new save, delete one item and retry successfully. Verify a failed write consumes no slot.
- [ ] Frontend contract · one returned item with five total, filtered results, count unavailable, stale count followed by rejection and unrelated server failure. Exercise all three callers.
- [ ] Round-trip zero debt, zero other income and zero service charges. Clear one field and check the next question, missing fields and progress agree in chat and viewer. Reject an unknown field.

## Implementation Log

### 2026-12-29
- Planning only. Review baseline frontend 9471034 and backend c70ccdb. In-memory checks reproduced the count and message mismatch. Concurrency remains a risk to test. No implementation or application tests in this ticket update.

### 2026-12-29 · Draft review
- [Backend #59](https://github.com/jasonlryan/HomeTruth-be/pull/59) at 1e57dc7 and [frontend #62](https://github.com/jasonlryan/HomeTruth-fe/pull/62) at 9930da6. Both drafted from current main after the KAN-65 merge.
- First review found repeated initial field names, cancelled edits retained by the viewer and an opportunity to avoid redundant counts. Add explicit rollback coverage, exercise old history and check the editor against the prior API. Baseline frontend lint reproduced two import-order errors in QuoteRequest.test.jsx. Move only the mock below imports to restore the gate.
- Isolated MySQL 8 authenticated route checks passed, including two users racing across item types. Initial frontend suite passed 370 tests. No investor data or demo services used.
