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

- [x] Reproduce the scripts/audit-source.cjs baseline. At backend a16af9f and frontend 6a0942d the counts were 251 and 75 repeated windows, with 16 and 19 candidate exports respectively. Record a retain, retire or investigate decision with caller evidence for each candidate.
- [x] Trace NoBudgetCalculator.jsx through imports, dynamic routing, flags, extension and external entry points. MortgageIntro is the component definition. Check the three active budget aliases and saved viewer separately.
- [x] Check askPropertySearch, submitQuizAnswer, saveConversation, getPrivacySettings, updatePrivacySettings, updatePropertyRecord, getDocumentChatHistory, updateAdminPartnerProgramme, getSavedBudgets and getSavedCalculationCount. Preserve supported public contracts. A missing client caller alone cannot justify deleting a backend route.

### 2. Remove verified residue

- [x] Audit frontend aos, date-fns, lucide-react, pdfjs-dist and @testing-library/user-event and backend nodemailer against application code, tests, scripts, build configuration, peers and lockfiles. Remove only confirmed unused packages and exclusive dependencies in reviewable groups.
- [x] Keep unresolved items with the missing evidence recorded. Retain supported lifecycle writes, browser extension, homepage reference and visual tooling, Sequelize and deployment entry points, nodemon scripts and required testing peers.

### 3. Prevent recurrence

- [x] Provide documented, repeatable checks for duplicate class or object members, unreachable modules, unused direct packages, API route and response mismatches, and newly duplicated blocks. Include dynamic and non-application entry points in the analysis.
- [x] Report file locations, rationale and supported exceptions. Keep heuristic findings advisory until verified. Record updated counts, explain changes and avoid silently resetting the baseline. Use existing local verification workflows.

## Regression tests

- [x] Seed isolated examples of a shadowed method, duplicate block, orphan module, unused package, missing endpoint and wrong response envelope. Confirm each is reported and corrected examples clear. Include legitimate aliases, re-exports, dynamic imports, test-only dependencies and CLI entry points.
- [x] Run clean dependency installs from lockfiles, full backend and frontend tests, lint and production build. Verify extension manifest assets, CLI paths, lifecycle operations and visual tooling still resolve.
- [x] Smoke-test Ask, all calculator aliases, saved budgets, quota, quiz, privacy settings, private previews, Admin downloads and search, and Partner reporting. Compare before/after counts and document remaining exceptions.

## Delivery and verification

- [x] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [x] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.

## Ontology → database → feature

The homeowner starts or reopens a personal affordability calculation. Person owns Budget calculation through budget_calculations.user_id → users.id. Check the real migration, storage fields, authenticated budget service and response consumed by all three calculator aliases and the saved viewer. The calculator carries existing inputs through reload. A missing or inaccessible record must never expose another person's calculation. Profile answers remain tied to the person, question and optional selection. Individual responses are outside Partner reporting.

Make this order a standing delivery rule across instructions, tickets, PRs and executable local checks. Every new or changed UI capability must name an implemented connected entity, physical storage and scoped service with test evidence before feature work. Where a mapping or necessary data is missing, address that gap first.

### 2026-12-30 · Reachability decisions

Reproduced the original scan on archived Git trees with the tracked file list. Backend a16af9f had 251 repeated windows and 16 candidate exports. Frontend 6a0942d had 75 and 19. At KAN-73 start, backend 10ab8a9 had 180 and 16, frontend 01439c7 had 20 and 17. The reductions predate this cleanup. The same nine-line algorithm now reports 180 and 15, and 20 and 12. There are no new duplicate windows. A caller in a new test can remove a name from the candidate list without changing production use.

#### Backend

| Decision | Candidates and caller evidence |
| --- | --- |
| Retire | isTopicalRequest appeared only in its declaration and shorthand export in askSurveyHandoff. The current survey predicates and actionForRequest are exercised in askSurveyHandoff.test.js. |
| Investigate | generalApiLimiter is an optional exported policy. The AI router installs the separate anonymous and authenticated policies. testEmailConnection is a SendGrid diagnostic. No application callers or proof that external operators have retired these exports. |
| Retain | AiQuery registers user associations in models/index.js. Its local notification alias merits separate model review. |
| Retain | validateOfficialText handles manual identity checks and parseManual is the default parser in applianceQuestionService. topicTokens supports request and evidence matching in askHomeHandover. TYPES supplies the device journey filters. safeURL filters item intelligence links. |
| Retain | CONSENT_SCOPES validates selections, PartnerAcquisitionContractError represents invalid inputs and consentTextHash binds the normalized version to the text in partnerAcquisitionContract. |
| Retain | PurchaseError and SurveyPassageError signal validation failures within their own services. DEFAULT_LIMIT and MAX_LIMIT bound chatPagination. |

#### Frontend

| Decision | Candidates and caller evidence |
| --- | --- |
| Retire | NoBudgetCalculator.jsx defines MortgageIntro. No importing file, lazy route, flag, extension manifest, script or external entry point resolved to it. BudgetChat starts the session itself for /budget, /budget-chat and /budget-calculator. BudgetChatViewer owns /budget/view/:id. The isDemoWorkspaceUser predicate had no imports or dynamic references. getDemoHomeHistory retains its own fixture checks. |
| Retain and repair | saveConversation delegates to saveAIChatConversation on PUT /api/ai_chat/toggle-saved. getDocumentChatHistory uses GET /api/user-documents/:id/chat-history. Preserve the distinct paginated /chats operation used by DocumentWorkspace. The two former client paths had no backend registration. |
| Retain | askPropertySearch has POST /api/properties in routes/zoppla/properties.js. getQuizQuestions and submitQuizAnswer have registered question and answer endpoints. The single-answer compatibility test preserves the latter. getPrivacySettings and updatePrivacySettings are used by DataPrivacySettings. |
| Retain | updatePropertyRecord and updateAdminPartnerProgramme correspond to the supported property and programme PATCH handlers. getKnowledgeBaseDocumentPreview matches the Admin preview route. No evidence of external retirement of these helpers. |
| Retain | getSavedBudgets reads allSaved and getSavedCalculationCount now reuses it. Tests distinguish the list, count and viewer response shapes. |
| Retain | lastCompleteMonth is a fallback in PartnerEvidencePanel. QuestionComposer is the Journey default. FirstAnswer and HomeRecordHandoff render within Journey. existingMatches, hasSurveyLocator and HandoverFields are used by their defining components. FALLBACK_CONSENT_SCOPES supplies the partner acquisition fallback. |

No backend route was removed. Searches covered tracked application files, tests, scripts, extension, flags, build configuration, dynamic imports and lockfile dependency and peer edges. Retired aos, date-fns, lucide-react, pdfjs-dist, @testing-library/user-event and nodemailer. Only the SendGrid comment mentioned nodemailer. Removed exclusive canvas binaries and AOS helpers without changing retained versions. Declared the existing locked Babel parser directly for development.

Retained env-cmd pending confirmation about external shell scripts. The empty config/config.js and old models/listings.js have no resolved application consumer. Check external deployment paths and legacy model loaders before removal. Preserve the supported propertyRelationshipLifecycle.transition, Sequelize and nodemon entry points, extension assets, required DOM testing peer, reference export and visual harness.

## Pre-merge review and evidence

- [Backend PR 64](https://github.com/jasonlryan/HomeTruth-be/pull/64) from 10ab8a91617b87fe2ec80765d6bebfe2f8833170 to 4a6e1eb4dd1acb50f96576645a013920d90b381c.
- [Frontend PR 67](https://github.com/jasonlryan/HomeTruth-fe/pull/67) from 01439c778e66a872a18c0ee8f5f5f2b9f4ea7930 to b611be99179f1774b7574ca0fcdf60c72e2c1af7.
- Reviewed both diffs twice against main. Fixed lint integration, untracked and committed UI detection and 13 missing table mappings. Rechecked ancestry, clean diffs and GitGuardian. No outstanding findings or review threads.
- [Delivery playbook](https://github.com/jasonlryan/hometruth/blob/main/docs/product/agent-delivery-playbook.md) and [domain model](https://github.com/jasonlryan/hometruth/blob/main/docs/product/hometruth-domain-model.md) updated at 7d25f02. The ontology covers 69 concepts, 148 relationships and all 80 domain tables. The migrated MySQL comparison covered 81 tables including SequelizeMeta, 914 columns and 183 foreign keys. Transactional fixtures exercised profile answers, budgets, saved notes, conversations and an invalid relationship.
- Frontend npm run lint rejects unmapped UI changes. Run npm run review with the paired backend and migrated scratch DB. Eight explicit workflow contracts provide initial coverage. Static analysis of 118 client calls and 236 routes cannot prove dynamic behaviour or access control. Heuristic findings remain advisory. These are local checks without GitHub branch enforcement.
- Clean installs, 357 backend tests, 400 frontend tests across 75 suites, 20 script and role checks, lint and production build passed. Existing chrome redeclaration and stale Browserslist warnings remain. CLI, extension, reference export and visual harness checks passed.
- Isolated production browser checks covered Ask with synthetic data, all calculator aliases and saved viewer, profile, settings, charts, notes and ontology navigation. Isolated API and MySQL checks covered private previews, Admin search and UTF-8 download, upload and removal, plus all four Partner programme types, consent, suppression, exports, audit and revocation. External services were stubbed.

## Completed on 30 December 2026

- Merged backend #64 first at 9216341055ad96b1a052c46e921cdd33a5a683bf, then frontend #67 at d6a7c1706c529646f5a940b55e6b1d5a2e25bd8b. Both trees matched the reviewed heads exactly. Fixes were confined to feature branches. GitGuardian passed with no open threads or requested changes. No independent GitHub review was submitted.
- Repeated the merged regression gate. All 357 backend, 400 frontend and 20 script checks passed, along with lint (existing warning), production build, source and ontology review and isolated Partner lifecycle, permissions and evidence checks. MySQL matched 81 tables, 914 columns and 183 foreign keys.
- Fast-forwarded both permanent main checkouts, installed clean locked dependencies and restarted once. Investor schema and all table counts matched before live testing. MySQL was healthy and Qdrant connected to existing collections.
- Chrome on localhost:3000 returned a live 1,252-character homepage answer (HTTP 200). Maya's populated Control Centre, reviewed survey, repair start, quota and profile passed. Robin, Admin's 1,000-address Brighton Data Room and profile ontology navigation passed.
- Five Partner checks initially skipped the required Open programme action. Repeating the established role-specific flow passed all seven login paths with aggregate-only access and the correct evidence or auditor view. Only guest chat claims, guest sessions and Partner access audit event counts changed during live checks.
