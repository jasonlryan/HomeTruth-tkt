# HT-371 · Consolidate shared behaviour and retire verified dead code

**Priority:** P2 · third, with optional P3 follow-through
**Repo:** both
**Jira:** [KAN-68](https://jasonryanhello.atlassian.net/browse/KAN-68)
**Created:** 2026-12-29
**Updated:** 2026-12-30

## Goal

Give repeated rules one tested implementation, remove obsolete paths and preserve existing homeowner, Admin and Partner journeys. Deliver separately reviewable phases under this ticket. Record evidence and remaining decisions after each phase.

## Dependencies and boundaries

- Start inventory and independent helpers immediately. HT-369 owns quota and budget fields. Wait for its contracts before retiring budget paths or moving those API methods. HT-370 owns document listing and must land before moving that client or controller path.
- Preserve the KAN-52 read policy in backend docs/property-read-access.md, HT-349 navigation and aggregate-only partner reporting. Preserve existing PropertyPerson, PropertyFact, PropertyDocument, PropertyTask and PilotEvent records and relationships.
- Exclude schema changes, data deletion, new permissions, redesign and blanket rewrites. Use isolated worktrees, fixtures and databases. Keep the running main demo untouched.

## Phases and acceptance criteria

### 1. Remove confirmed residue and inventory dormant modules
- [x] Recheck and remove the unused placeholder validateToken in Controllers/userControler/auth.js:390, unused arrays and commented sections in src/pages/AboutUs.jsx, obsolete budget routes/imports in src/App.js and superseded comments in src/api/api.js.
- [x] Record a retain, retire or investigate decision with caller evidence for each group below. Remove only proven unused paths and their exclusive imports or dependencies. Keep unresolved candidates with the missing evidence documented.
  - Frontend · Aiassistant, AskAIA, BudgetCalculator, BudgetQAEditor, BudgetHistory, AttitudinalQuizModal, quizUtils, CallToAction, FinalCTA, PremiumFeatures, PricingPlans, Resources and reportWebVitals.
  - Backend · Controllers/budgetCalculation/ai_chat.js, clearChatHistory, helpers/{constants,extractInformation,progress,validations}, legacy Controllers/zoopla modules, services/ollamaService.js and utils/emailTemplates.js.
- [x] Check dynamic imports, route mounts, operational scripts, external consumers, tests, feature flags and extension entry points. Preserve the active property1.js route. Do not infer removal from import counts for lifecycle services, CLI configuration or browser extensions.

### 2. Extract repeated helpers and components
- [x] Move best-effort event recording from propertyDocumentService, propertyFactService, propertyTaskService and partnerOnboardingService into pilotAnalyticsService. Preserve options, transaction propagation and failure isolation.
- [x] Share matching controller error handling with explicit public fields and safe server errors. Preserve status, message and domain-specific metadata such as inviteStatus.
- [x] Share answer Markdown between AskAI and Dashboard, preserving link safety, streaming, actions and the homepage reveal. Share equivalent date formatting and loading skeletons between AdminDataAccess and AdminReportingDashboard.

### 3. Consolidate access and document processing behind tests
- [x] Characterise permissions before extraction. Use named userId and propertyId arguments across propertyRecordService, propertyDocumentService, propertyFactService and propertyTaskService. Reuse propertyReadPermission. Preserve domain errors, 404 versus 403 decisions, locks, transaction context and per-source checks.
- [x] Compare documentController and userDocumentController with utils/documentProcessor.js. Extract only equivalent validation, processing, concurrency and result handling. Keep private ownership, storage destinations, access rules and indexing policies separate.

### 4. P3 follow-through and prevention
- [x] Move touched src/api/api.js methods into domain modules behind compatible exports. Extract independently testable responsibilities from AskAI and KnowledgeBaseAdmin as touched. Record deferrals for unrelated large files.
- [x] Baseline duplicate blocks and unreachable exports with documented exceptions. Demonstrate a newly introduced duplicate or orphan is reported. Review existing fact taxonomy, action vocabulary and event definitions before introducing any further registry. Document decisions and avoid parallel definitions.

## Regression tests

- [x] Phase 1 · build the frontend and smoke-test Ask, saved budgets, calculator aliases, Admin and the active property route. Verify retained extension, CLI and operational entry points still resolve.
- [x] Phase 2 · force analytics failure and verify the primary action succeeds. Check event payload and transaction forwarding on success. Exercise expected client errors and unexpected server errors. Compare live and saved answers containing headings, links and code, absent dates and loading states.
- [x] Phase 3 · test wrong user/home, future start, end today, expired and valid relationships, insufficient write permission and hidden evidence across all four services. Verify update locks and rollback. Test valid, invalid, oversized and mixed batch uploads in each document domain, including cross-user visibility.
- [x] Phase 4 · run affected suites, production frontend build and HT-369/370 regressions. On isolated fixtures verify a homepage answer with evidence present and absent, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting. Record any gaps and before/after duplicate counts.

## Implementation Log

### 2026-12-29
- Planning only. Static review baseline frontend 9471034 and backend c70ccdb. Missing import paths are leads, not deletion approval. No application changes or regression runs in this update.

## KAN-68 review handoff

- [Backend PR 61](https://github.com/jasonlryan/HomeTruth-be/pull/61) from 9a96994 to 4fb242c
- [Frontend PR 64](https://github.com/jasonlryan/HomeTruth-fe/pull/64) from 8f612a5 to a15c84d
- Both merged to main. See completion evidence below.

### Phase 1

Retired all listed frontend candidates after checking routes, lazy imports, operational scripts, tests, flags and extension references. FinalCTA was the only consumer of CallToAction and neither had a mounted caller. BudgetChat serves all three aliases, BudgetChatViewer shows saved records, MortgageIntro still uses NoBudgetCalculator, and AdminWorkspace uses AdminResources. Removed the exclusive web-vitals dependency and superseded comments, arrays and placeholder validation.

Retired the unmounted budget chatbot, clearChatHistory and its obsolete helper group. The active field contract uses budgetFields. Removed commented Zoopla implementations, unused email template file and unreferenced ollamaService plus its exclusive dependencies. The authenticated properties endpoint still reaches property1 and rejects missing input. Retained lifecycle services and non-application entry points. Verified all extension manifest resources in source and build, parsed popup.jsx, resolved Sequelize CLI paths and checked relative requires in 53 operational scripts. No external consumers were identified in the workspace. The browser extension was not installed or tested against live Zoopla.

### Phase 2

Centralised best-effort analytics and four matching controller error handlers. A forced analytics exception left the upload and link committed. Verified event data, transaction identity, client messages, inviteStatus and sanitised server errors. Shared Markdown and Admin display helpers retain the surrounding streaming, save actions and separate homepage reveal. Tested missing dates, skeletons, headings, code and protected external links.

### Phase 3

Ran the access characterisation suite before extraction. All four domains now use explicit user, home and permission inputs with propertyReadPermission. Checked wrong user/home, future and expired relationships, end today, insufficient permissions, private evidence, row locks and rollback. Shared multipart admission only. DocumentProcessor already handles extraction. Library batching and private per-file transactions, ownership, storage, cleanup and vector compensation differ and remain separate. Both upload policies passed valid, invalid, mixed and oversized multipart tests. Private visibility and the shared library were exercised separately.

### Phase 4

All 151 public API export names match main. Budget, saved items and document library use one client and unchanged session interceptors. Isolated Ask property context and knowledge error handling. Retained FACT_TAXONOMY, actionVocabulary.json and pilot event category definitions as the existing authorities. Deferred broader page rewrites and unrelated export removals.

Run `node scripts/audit-source.cjs . --details` in the frontend and substitute the backend path for the second scan. Repeated nine-line windows of at least 160 characters fell from 262 to 75 frontend and 292 to 251 backend. Named export candidates went from 19 to 19 frontend and 18 to 16 backend. These are overlapping windows and name-based leads, not proof of dead code. Tests cover a newly copied block, orphan, forwarding module and CommonJS names. Default exports, dynamic callers, aliases, same-file reuse, public API compatibility, lifecycle hooks and CLI or extension entry points need manual review.

### Final checks

The draft review found an optional permission argument and a scan that counted re-exports as consumers. Fixed both only on the feature branches, tested missing and unknown permissions, and repeated the main-to-head review. No outstanding findings or review threads. GitGuardian passed on both heads.

346 backend tests passed with isolated KAN-62, HT-369 and HT-370 MySQL databases. 378 frontend tests and 14 launcher and audit checks passed. Production build passed. Lint had zero errors and one pre-existing chrome global warning in src/popup.jsx.

Chrome on a separate seeded project verified Maya’s saved follow-up after reload, quota and recommendations, 1,000 Brighton addresses, and Sponsor, Programme Manager, Analyst and Privacy Auditor logins. HTTP checks verified aggregate 5 of 10 engagement, suppression, audit and export restrictions. Verified Admin literal search, pagination, last-result deletion, upload and clearing search against MySQL with stubbed vectors. Calculator starts and saved conversation, Ask and Dashboard formatting, and homepage answers with and without a source link used deterministic responses. No live AI generation or investor data was used. The permanent demo was left running unchanged.

## 2026-12-30 · Completed after main demo verification

- Reviewed both unchanged patches again. GitGuardian passed, with no unresolved findings or threads. [Backend PR 61](https://github.com/jasonlryan/HomeTruth-be/pull/61) merged first at a16af9ff3b610d4d1306e990185bf2baf4a2b912, then [frontend PR 64](https://github.com/jasonlryan/HomeTruth-fe/pull/64) at 6a0942de2036761bd8fea834c7621771043fbfac. Each merge tree matched the reviewed head. No Actions runs were listed.
- On the merged code, all 346 backend tests, 378 frontend tests and 14 script checks passed. Production build passed. Lint reported the existing popup.jsx chrome warning. Repeated the populated library search, deletion, upload and clear checks on disposable MySQL with stubbed vector writes.
- Started the previously stopped investor MySQL container with its existing volume. Fast-forwarded both permanent main checkouts and performed one coordinated restart. Schema and table counts matched immediately after restart. Qdrant reused both existing collections. No reset, reseed or migration on the demo.
- On localhost:3000 the live homepage returned HTTP 200 and a 1,214-character answer. Maya’s populated Control Centre, repair evidence and saved-item quota, Admin’s 1,000-address Brighton Data Room and all four Partner roles passed. The separate insurer API was offline. Started it with its existing launcher on 8364, then repeated every role check successfully, including the three insurer roles and Robin. Only guest chat sessions, guest claims and partner audit counts changed during verification. Both main checkouts clean.
