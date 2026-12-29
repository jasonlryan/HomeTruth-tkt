# HT-370 · Find knowledge-base documents across every page

**Priority:** P1 · second, independent of HT-369
**Repo:** both
**Jira:** [KAN-67](https://jasonryanhello.atlassian.net/browse/KAN-67)
**Created:** 2026-12-29
**Updated:** 2026-12-29

## Goal

An authorised admin can find a matching knowledge-base document regardless of which page is open, with accurate result counts and navigation.

## Evidence and scope

Frontend src/pages/KnowledgeBaseAdmin.jsx (221–274, 549–625) filters the loaded page twice. Its allDocuments state contains only that page. Frontend src/api/api.js (659–669) omits search. Backend Controllers/documentController.js (195–226) already supports a narrower search before pagination.

Use the existing Document model in models/documents.js and GET /api/documents/documents. Keep private UserDocument and property evidence separate. Exclude semantic retrieval, corpus reindexing, upload refactoring and new access grants.

## Dependencies

No upstream blocker. HT-325 covers ingestion and is independent. Phase 2 consumes phase 1. Agree the list contract before HT-371 extracts shared document or API code.

## Phases and acceptance criteria

### 1. Make the API responsible for matching
- [x] Verify the mapping of displayed document identifiers, tags, category and source. Support those fields and title while preserving existing filename matches and filters.
- [x] Apply visibility and matching before counting and pagination. Return matching totals, stable page order including ties and no duplicate rows. Empty searches retain normal list behaviour.

### 2. Use one document list in Admin
- [x] Forward the submitted search and page through the API client. Reset to page one for a new search or clear. Preserve the active query across paging, refresh and mutations.
- [x] Remove duplicate local predicates and redundant collections. Use the server total in the result summary. A late response cannot overwrite a newer query.
- [x] Distinguish loading, error, empty library and no matches. Handle removal of the last result on a page.

## Regression tests

- [x] Seed 25 synthetic knowledge-base records, page size ten. From page one find a unique record originally on page three. Repeat before the initial list has loaded.
- [x] Exercise each advertised field, filenames, mixed case, whitespace, literal wildcard characters and combined filters. Verify matching totals and page boundaries with 12 matches.
- [x] Change queries rapidly with reversed response order, clear, retry a failed request, upload a match and delete the final result on page two. Verify the list and totals each time.
- [x] Confirm unauthenticated access fails and a private upload containing the same term appears in neither rows nor counts.

## Implementation Log

### 2026-12-29
- Planning only. Traced frontend 9471034 and backend c70ccdb from the routed Admin screen to the paginated query. Field mappings require confirmation during implementation. No application tests run for this update.

### 2026-12-29 · KAN-67 draft review
- [Backend #60](https://github.com/jasonlryan/HomeTruth-be/pull/60) at 31444b3 and [frontend #63](https://github.com/jasonlryan/HomeTruth-fe/pull/63) at 098ff93. Existing list access remains authenticated, the Admin page remains role protected and private userDocuments are excluded.
- Initial MySQL 8 test passed with 25 tied rows and one private record. Four UI tests passed. Review traced a false positive in the mocked upload check. Admin sent the file to the private endpoint and only metadata to the shared library. The shared endpoint requires a file, URL or content. Correct the Admin caller to use its existing single-document endpoint and exercise the real HTTP contract. No processing, indexing or homeowner upload refactor.
- Exercise displayed fallback hashes independently of assigned document IDs, guard against false matches on unshown hashes and confirm special-character encoding through the client.

### 2026-12-29 · KAN-67 review and local gate
- Backend main 63fe473a658d39c87967392f95ee1e1ae1788b41 to 1eaf351561f5f2d4cd2cf85522f229f7c0627645. Frontend main d1c6856800960a03f518bcff6bfb072594bbe080 to 77b2b278b2df9e7d7a91a1e958a483e0c86f4115. Both draft PRs reviewed again from clean main. All repairs on codex/ht-370-document-search. No remaining actionable findings.
- Search uses the shared documents table only. Matches title, filenames, assigned ID, fallback hash where displayed, numeric ID, category, individual JSON tags, source and URL. Exact category and entry-method filters compose with text. Order by processedAt then id descending. A submitted filter is independent of the draft text. The server supplies totals.
- Corrected the Admin upload caller to send one multipart request to the existing shared knowledge endpoint. The picker follows its PDF, DOCX and TXT limit of 10 MB. Files are submitted separately from URLs and typed content. No change to private upload handling or vector processing.
- Backend node --test tests/*.test.js scripts/investor-demo/main-demo.test.cjs passed 337 tests including HT370_MYSQL_PORT against disposable MySQL 8. Two unrelated opt-in fixtures skipped (KAN-62 and HT-369). Frontend passed 375 tests in 65 suites, production build and lint with the existing popup.jsx warning.
- Authenticated Chrome on the exact feature build and API, synthetic admin, 25 shared documents. Verified literal search for 50% & across three pages, deleting the only result on page two, returning to page one, real multipart TXT upload, updated matching total and clear. External vector writes, index listing and unrelated services were stubbed. Isolated database removed. Main demo unchanged.
- Both PRs transitioned to ready once. GitGuardian passed, no Actions runs listed, no submitted reviews or unresolved threads. Both heads CLEAN and MERGEABLE. Jira KAN-67 is In Review. Merge backend first. Ticket remains open pending integration and demo verification.

### 2026-12-29 · Completed after main demo verification

- Final review from clean main confirmed both patches unchanged since the repair loop. No unresolved findings, review threads or change requests. GitGuardian passed. No separate human review or GitHub Actions run recorded.
- Merged [backend #60](https://github.com/jasonlryan/HomeTruth-be/pull/60) first at 9a969949e32d2f2c537a22d716dea66e7cfef335, then [frontend #63](https://github.com/jasonlryan/HomeTruth-fe/pull/63) at 8f612a5e99c4e6a5f6982b296a1fbbe6e936e6de. Both merge trees exactly matched the reviewed heads. Fast-forwarded the permanent main checkouts and performed one managed restart.
- Repeat gate passed with 337 backend tests including the MySQL library test and launcher guards, 375 frontend tests, production build and lint. KAN-62 and HT-369 opt-in fixtures skipped. Existing popup.jsx warning remains.
- Live Admin on localhost:3000 had zero shared SQL sources before and after cutover. Tested the empty state, literal search including special characters, no matches, refresh, clear and unauthenticated HTTP 401. Verified shared vector guidance separately. Maya could retrieve her survey and Admin could not.
- Repeated populated tests on the tree-identical isolated build with a fresh MySQL 8 fixture. Chrome found a third-page source, removed the only match on page two and returned to page one, then uploaded a TXT document into the active filter and cleared it. Vector operations were stubbed for fixture writes. No live uploads, deletions, reseeding or reindexing.
- Live homepage returned HTTP 200 and a 1,436-character answer. Maya’s populated Control Centre, repair evidence and saved-item allowance, Admin’s 1,000-address Brighton Data Room, all four Partner roles, the three preview roles and Robin passed. Database schema and row counts matched immediately after restart. Only guest chat sessions, guest claims and partner audit counts changed after the checks. Both main checkouts clean. Local demo only.
