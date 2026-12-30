# HT-373 · Consolidate quiz validation, business rules and shared UI behaviour

**Priority:** P2
**Repo:** both
**Jira:** [KAN-72](https://jasonryanhello.atlassian.net/browse/KAN-72)
**Created:** 2026-12-30
**Updated:** 2026-12-30

## Goal

Keep one implementation of each repeated rule while preserving API responses, user journeys and Partner reporting boundaries. Address raw quiz logging first.

## Dependencies and boundaries

Use the shipped [KAN-66 / HT-369](https://jasonryanhello.atlassian.net/browse/KAN-66) budget and quota contracts and [KAN-68 / HT-371](https://jasonryanhello.atlassian.net/browse/KAN-68) shared helpers. Work can start independently of [KAN-71 / HT-372](https://jasonryanhello.atlassian.net/browse/KAN-71). Coordinate shared API edits and leave document contracts and Admin entry forms to that ticket.

## Phases and acceptance criteria

### 1. Protect and normalise quiz answers

- [x] Remove raw user, question, option and answer logging from Controllers/quiz/quizAnswerController.js. Verify success and error logs with sentinel input.
- [x] Characterise create, update and batch rules before sharing validation. Centralise supported types, question and option checks, answer storage shapes and existing rating bounds. Preserve single-request errors and per-item batch outcomes. Document any conflicting behaviour before changing it.
- [x] Share frontend answer encoding where both paths remain supported. Preserve the public API until caller checks are complete.

### 2. Share backend rules

- [x] Use services/budgetFields.js and one conversation response builder for both branches in budget_calculation.js. Preserve current versus next question, errors, completed answers, estimate readiness, saved-item quota and history.
- [x] Extract matching notification and privacy persistence operations and equivalent public user response fields. Preserve per-domain defaults, validation, allowed fields, role checks and session behaviour. Keep sensitive fields out of responses.
- [x] Share equivalent cohort query options in pilotAnalyticsService. Preserve property-specific selection, fallback order, transaction context, consent, aggregate suppression and role restrictions.

### 3. Consolidate frontend interactions

- [x] Share the AskAI question composer across initial and ongoing conversations. Preserve focus, keyboard and button submission, streaming, cancellation, search toggle, question limits and property scope. Keep homepage reveal independent.
- [x] Adopt existing privacy GET and PUT helpers. Share matching loading, save, reset, error and timer behaviour with notifications. Preserve domain mappings and unsaved edits.
- [x] Reuse matching reporting chart presentation and AnswerMarkdown in compatible SavedNotes views. Retain chart-specific labels, no-data behaviour, safe links and saved-note actions. Record any intentional differences.

## Regression tests

- [x] Exercise all four quiz types through create, update and mixed batch. Test invalid options, missing values, rating boundaries 50000 and 750000 and adjacent invalid values. Assert stored values, response shape and log redaction.
- [x] Compare valid, invalid, unanswered and completed budget turns. Verify saved budget reload, edits and quota enforcement. Exercise profile, admin and extension sessions, settings defaults, failed saves, resets and retention validation.
- [x] Test both Ask layouts and keyboard submission during streaming, focus, switching homes, saved answers with links and code, empty charts, and Partner aggregation with small cohorts, fallback selection, audit and export restrictions.

## Delivery and verification

- [x] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [x] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.

### 2026-12-30 · Implementation and review

- [Backend PR 63](https://github.com/jasonlryan/HomeTruth-be/pull/63) from ab701d185350fca107d5a590ed8806e8f43068b3 to 0325b911d2cff60dcf1e21fedf1ea7b8e90c1c2d.
- [Frontend PR 66](https://github.com/jasonlryan/HomeTruth-fe/pull/66) from 7ad8d53117c77a92f757ddd05871a9c591d7b549 to 63ebbc740c63e393a4aab8e9b41b615020f8b05d.
- Phase 1 uses profile language for customers and reporting. Retained /quiz and existing API and storage names. Baseline tests confirmed scalar multiple choice on create only, omitted versus null single-choice answers, differing error messages, create/update statuses and item-level batch failures. Preserved these contracts. Removed raw answer logging and verified success and failure with sentinel data.
- Phase 2 shares budget replies, settings persistence, explicit public user fields and property-first cohort lookup. No-op updates re-read the user row before creating defaults. Session roles and extension redirects remain distinct. Tests covered current and next questions, history, completion, edits, reload, quota, retention and transaction-scoped fallback.
- Phase 3 shares Ask controls, settings state, date charts and saved-answer markdown. Kept Ask layout colours, independent homepage reveal, existing unlimited question policy, privacy-only reset, notification mappings, chart series and separate budget history rendering.
- Reviewed both drafts against current main. The profile editor could display an omitted answer as cleared. Fixed only on the feature branch. Confirmed results now drive the saved view and failed drafts remain editable. Existing answers need replacements because omission leaves them stored. Added retry, cancellation and omission tests. Second review found no remaining actionable issues or review threads.
- Final local checks passed with 355 backend, 397 frontend and 14 script tests, no skips, production build and lint with one existing popup.jsx chrome warning. Playwright verified profile save and reload against the synthetic API, settings, Ask keyboard and button submission, focus, pending sends, cancellation, saved links and code, and empty charts. Ask replies and chart data used fixtures. No live model calls.
- Isolated API on 18372 and MySQL on 13372 verified all four profile types, mixed batch, persisted settings and Partner HTTP logins, 5 of 10 aggregate, small-cell suppression, audit permissions and export restrictions. Demo ports 3000 and 8360 and investor volumes were left in place.

## 2026-12-30 · Completed after main demo verification

- Reviewed both PRs against current main. All code changes stayed on the feature branches. No outstanding findings or review threads. GitGuardian passed on both final heads. GitHub Actions listed no merge runs.
- [Backend PR 63](https://github.com/jasonlryan/HomeTruth-be/pull/63) merged first at 10ab8a91617b87fe2ec80765d6bebfe2f8833170. [Frontend PR 66](https://github.com/jasonlryan/HomeTruth-fe/pull/66) included the ontology update at e944968573e8f1f71a5075028a09f67e4a0a307f and merged at 01439c778e66a872a18c0ee8f5f5f2b9f4ea7930. Both merge trees matched the reviewed heads.
- The Admin ontology and [domain model](https://github.com/jasonlryan/hometruth/blob/main/docs/product/hometruth-domain-model.md#customer-profile) now identify Customer profile, Profile question, Profile option and Profile answer. Answers belong to a person. Completion grants no consent or Partner access. The four foreign keys match the database atlas and baseline migration. Legacy quiz names remain in storage and routes.
- Both final head and merge runs passed 355 backend, 398 frontend and 14 script checks. Production builds passed. Lint retained one existing popup.jsx warning. Chrome verified the profile, settings, Ask layouts, saved links and code, empty Admin charts and both guide links.
- Fast-forwarded both permanent main checkouts with one coordinated restart. Schema and counts matched immediately afterwards. No migrations, reseeding or volume replacements. Only guest chat claims, guest sessions and Partner audit counts changed during live verification.
- On localhost:3000 the homepage returned HTTP 200 with a 1,439-character answer. Maya’s populated Control Centre, repair evidence, allowance and Your profile passed. The main fixture has zero profile questions. Populated save and reload were verified in isolation. Admin showed 1,000 Brighton addresses and both ontology links worked.
- Recovered the separate insurer MySQL container after a Docker out-of-memory stop using its existing volume. Verified healthy. All four Partner roles, three insurer roles and Robin passed. Opened programme details for non-sponsors and verified aggregate views and definitions-only auditor views.
