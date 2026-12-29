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
- [ ] Verify the mapping of displayed document identifiers, tags, category and source. Support those fields and title while preserving existing filename matches and filters.
- [ ] Apply visibility and matching before counting and pagination. Return matching totals, stable page order including ties and no duplicate rows. Empty searches retain normal list behaviour.

### 2. Use one document list in Admin
- [ ] Forward the submitted search and page through the API client. Reset to page one for a new search or clear. Preserve the active query across paging, refresh and mutations.
- [ ] Remove duplicate local predicates and redundant collections. Use the server total in the result summary. A late response cannot overwrite a newer query.
- [ ] Distinguish loading, error, empty library and no matches. Handle removal of the last result on a page.

## Regression tests

- [ ] Seed 25 synthetic knowledge-base records, page size ten. From page one find a unique record originally on page three. Repeat before the initial list has loaded.
- [ ] Exercise each advertised field, filenames, mixed case, whitespace, literal wildcard characters and combined filters. Verify matching totals and page boundaries with 12 matches.
- [ ] Change queries rapidly with reversed response order, clear, retry a failed request, upload a match and delete the final result on page two. Verify the list and totals each time.
- [ ] Confirm unauthenticated access fails and a private upload containing the same term appears in neither rows nor counts.

## Implementation Log

### 2026-12-29
- Planning only. Traced frontend 9471034 and backend c70ccdb from the routed Admin screen to the paginated query. Field mappings require confirmation during implementation. No application tests run for this update.
