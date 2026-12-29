# HT-371 · Consolidate shared behaviour and retire verified dead code

**Priority:** P2 · third, with optional P3 follow-through
**Repo:** both
**Jira:** [KAN-68](https://jasonryanhello.atlassian.net/browse/KAN-68)
**Created:** 2026-12-29
**Updated:** 2026-12-29

## Goal

Give repeated rules one tested implementation, remove obsolete paths and preserve existing homeowner, Admin and Partner journeys. Deliver separately reviewable phases under this ticket. Record evidence and remaining decisions after each phase.

## Dependencies and boundaries

- Start inventory and independent helpers immediately. HT-369 owns quota and budget fields. Wait for its contracts before retiring budget paths or moving those API methods. HT-370 owns document listing and must land before moving that client or controller path.
- Preserve the KAN-52 read policy in backend docs/property-read-access.md, HT-349 navigation and aggregate-only partner reporting. Preserve existing PropertyPerson, PropertyFact, PropertyDocument, PropertyTask and PilotEvent records and relationships.
- Exclude schema changes, data deletion, new permissions, redesign and blanket rewrites. Use isolated worktrees, fixtures and databases. Keep the running main demo untouched.

## Phases and acceptance criteria

### 1. Remove confirmed residue and inventory dormant modules
- [ ] Recheck and remove the unused placeholder validateToken in Controllers/userControler/auth.js:390, unused arrays and commented sections in src/pages/AboutUs.jsx, obsolete budget routes/imports in src/App.js and superseded comments in src/api/api.js.
- [ ] Record a retain, retire or investigate decision with caller evidence for each group below. Remove only proven unused paths and their exclusive imports or dependencies. Keep unresolved candidates with the missing evidence documented.
  - Frontend · Aiassistant, AskAIA, BudgetCalculator, BudgetQAEditor, BudgetHistory, AttitudinalQuizModal, quizUtils, CallToAction, FinalCTA, PremiumFeatures, PricingPlans, Resources and reportWebVitals.
  - Backend · Controllers/budgetCalculation/ai_chat.js, clearChatHistory, helpers/{constants,extractInformation,progress,validations}, legacy Controllers/zoopla modules, services/ollamaService.js and utils/emailTemplates.js.
- [ ] Check dynamic imports, route mounts, operational scripts, external consumers, tests, feature flags and extension entry points. Preserve the active property1.js route. Do not infer removal from import counts for lifecycle services, CLI configuration or browser extensions.

### 2. Extract repeated helpers and components
- [ ] Move best-effort event recording from propertyDocumentService, propertyFactService, propertyTaskService and partnerOnboardingService into pilotAnalyticsService. Preserve options, transaction propagation and failure isolation.
- [ ] Share matching controller error handling with explicit public fields and safe server errors. Preserve status, message and domain-specific metadata such as inviteStatus.
- [ ] Share answer Markdown between AskAI and Dashboard, preserving link safety, streaming, actions and the homepage reveal. Share equivalent date formatting and loading skeletons between AdminDataAccess and AdminReportingDashboard.

### 3. Consolidate access and document processing behind tests
- [ ] Characterise permissions before extraction. Use named userId and propertyId arguments across propertyRecordService, propertyDocumentService, propertyFactService and propertyTaskService. Reuse propertyReadPermission. Preserve domain errors, 404 versus 403 decisions, locks, transaction context and per-source checks.
- [ ] Compare documentController and userDocumentController with utils/documentProcessor.js. Extract only equivalent validation, processing, concurrency and result handling. Keep private ownership, storage destinations, access rules and indexing policies separate.

### 4. P3 follow-through and prevention
- [ ] Move touched src/api/api.js methods into domain modules behind compatible exports. Extract independently testable responsibilities from AskAI and KnowledgeBaseAdmin as touched. Record deferrals for unrelated large files.
- [ ] Baseline duplicate blocks and unreachable exports with documented exceptions. Demonstrate a newly introduced duplicate or orphan is reported. Review existing fact taxonomy, action vocabulary and event definitions before introducing any further registry. Document decisions and avoid parallel definitions.

## Regression tests

- [ ] Phase 1 · build the frontend and smoke-test Ask, saved budgets, calculator aliases, Admin and the active property route. Verify retained extension, CLI and operational entry points still resolve.
- [ ] Phase 2 · force analytics failure and verify the primary action succeeds. Check event payload and transaction forwarding on success. Exercise expected client errors and unexpected server errors. Compare live and saved answers containing headings, links and code, absent dates and loading states.
- [ ] Phase 3 · test wrong user/home, future start, end today, expired and valid relationships, insufficient write permission and hidden evidence across all four services. Verify update locks and rollback. Test valid, invalid, oversized and mixed batch uploads in each document domain, including cross-user visibility.
- [ ] Phase 4 · run affected suites, production frontend build and HT-369/370 regressions. On isolated fixtures verify a homepage answer with evidence present and absent, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting. Record any gaps and before/after duplicate counts.

## Implementation Log

### 2026-12-29
- Planning only. Static review baseline frontend 9471034 and backend c70ccdb. Missing import paths are leads, not deletion approval. No application changes or regression runs in this update.
