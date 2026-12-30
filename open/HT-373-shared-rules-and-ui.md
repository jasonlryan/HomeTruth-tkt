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

- [ ] Remove raw user, question, option and answer logging from Controllers/quiz/quizAnswerController.js. Verify success and error logs with sentinel input.
- [ ] Characterise create, update and batch rules before sharing validation. Centralise supported types, question and option checks, answer storage shapes and existing rating bounds. Preserve single-request errors and per-item batch outcomes. Document any conflicting behaviour before changing it.
- [ ] Share frontend answer encoding where both paths remain supported. Preserve the public API until caller checks are complete.

### 2. Share backend rules

- [ ] Use services/budgetFields.js and one conversation response builder for both branches in budget_calculation.js. Preserve current versus next question, errors, completed answers, estimate readiness, saved-item quota and history.
- [ ] Extract matching notification and privacy persistence operations and equivalent public user response fields. Preserve per-domain defaults, validation, allowed fields, role checks and session behaviour. Keep sensitive fields out of responses.
- [ ] Share equivalent cohort query options in pilotAnalyticsService. Preserve property-specific selection, fallback order, transaction context, consent, aggregate suppression and role restrictions.

### 3. Consolidate frontend interactions

- [ ] Share the AskAI question composer across initial and ongoing conversations. Preserve focus, keyboard and button submission, streaming, cancellation, search toggle, question limits and property scope. Keep homepage reveal independent.
- [ ] Adopt existing privacy GET and PUT helpers. Share matching loading, save, reset, error and timer behaviour with notifications. Preserve domain mappings and unsaved edits.
- [ ] Reuse matching reporting chart presentation and AnswerMarkdown in compatible SavedNotes views. Retain chart-specific labels, no-data behaviour, safe links and saved-note actions. Record any intentional differences.

## Regression tests

- [ ] Exercise all four quiz types through create, update and mixed batch. Test invalid options, missing values, rating boundaries 50000 and 750000 and adjacent invalid values. Assert stored values, response shape and log redaction.
- [ ] Compare valid, invalid, unanswered and completed budget turns. Verify saved budget reload, edits and quota enforcement. Exercise profile, admin and extension sessions, settings defaults, failed saves, resets and retention validation.
- [ ] Test both Ask layouts and keyboard submission during streaming, focus, switching homes, saved answers with links and code, empty charts, and Partner aggregation with small cohorts, fallback selection, audit and export restrictions.

## Delivery and verification

- [ ] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [ ] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.
