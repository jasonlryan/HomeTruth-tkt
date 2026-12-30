# HT-374 · Retire verified unused code and add regression checks

**Priority:** P3
**Repo:** both
**Jira:** [KAN-73](https://jasonryanhello.atlassian.net/browse/KAN-73)
**Created:** 2026-12-30
**Updated:** 2026-12-30

## Goal

Remove only proven unused paths and dependencies. Make new duplication, overridden methods and incompatible API contracts visible before review.

## Dependencies and boundaries

Start inventory and checks from [KAN-68 / HT-371](https://jasonryanhello.atlassian.net/browse/KAN-68). Reconcile document consumers with [KAN-71 / HT-372](https://jasonryanhello.atlassian.net/browse/KAN-71) and quiz, settings and budget callers with [KAN-72 / HT-373](https://jasonryanhello.atlassian.net/browse/KAN-72) before retiring overlapping exports or setting the final baseline. Independent work can proceed in parallel.

## Phases and acceptance criteria

### 1. Establish reachability

- [ ] Reproduce the scripts/audit-source.cjs baseline. At backend a16af9f and frontend 6a0942d the counts were 251 and 75 repeated windows, with 16 and 19 candidate exports respectively. Record a retain, retire or investigate decision with caller evidence for each candidate.
- [ ] Trace NoBudgetCalculator.jsx through imports, dynamic routing, flags, extension and external entry points. MortgageIntro is the component definition. Check the three active budget aliases and saved viewer separately.
- [ ] Check askPropertySearch, submitQuizAnswer, saveConversation, getPrivacySettings, updatePrivacySettings, updatePropertyRecord, getDocumentChatHistory, updateAdminPartnerProgramme, getSavedBudgets and getSavedCalculationCount. Preserve supported public contracts. A missing client caller alone cannot justify deleting a backend route.

### 2. Remove verified residue

- [ ] Audit frontend aos, date-fns, lucide-react, pdfjs-dist and @testing-library/user-event and backend nodemailer against application code, tests, scripts, build configuration, peers and lockfiles. Remove only confirmed unused packages and exclusive dependencies in reviewable groups.
- [ ] Keep unresolved items with the missing evidence recorded. Retain supported lifecycle writes, browser extension, homepage reference and visual tooling, Sequelize and deployment entry points, nodemon scripts and required testing peers.

### 3. Prevent recurrence

- [ ] Provide documented, repeatable checks for duplicate class or object members, unreachable modules, unused direct packages, API route and response mismatches, and newly duplicated blocks. Include dynamic and non-application entry points in the analysis.
- [ ] Report file locations, rationale and supported exceptions. Keep heuristic findings advisory until verified. Record updated counts, explain changes and avoid silently resetting the baseline. Use existing local verification workflows.

## Regression tests

- [ ] Seed isolated examples of a shadowed method, duplicate block, orphan module, unused package, missing endpoint and wrong response envelope. Confirm each is reported and corrected examples clear. Include legitimate aliases, re-exports, dynamic imports, test-only dependencies and CLI entry points.
- [ ] Run clean dependency installs from lockfiles, full backend and frontend tests, lint and production build. Verify extension manifest assets, CLI paths, lifecycle operations and visual tooling still resolve.
- [ ] Smoke-test Ask, all calculator aliases, saved budgets, quota, quiz, privacy settings, private previews, Admin downloads and search, and Partner reporting. Compare before/after counts and document remaining exceptions.

## Delivery and verification

- [ ] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [ ] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.
