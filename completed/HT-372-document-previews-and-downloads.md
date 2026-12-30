# HT-372 · Fix document previews and Admin downloads

**Priority:** P1
**Repo:** both
**Jira:** [KAN-71](https://jasonryanhello.atlassian.net/browse/KAN-71)
**Created:** 2026-12-30
**Updated:** 2026-12-30

## Goal

Let homeowners preview the right document and let Admin users tell exactly what they can download. Keep private files and shared knowledge separate.

## Dependencies and boundaries

Build on [KAN-67 / HT-370](https://jasonryanhello.atlassian.net/browse/KAN-67) library search and [KAN-68 / HT-371](https://jasonryanhello.atlassian.net/browse/KAN-68) upload and access policies. Both shipped. Agree the response contract before changing consumers. Preserve KAN-52 ownership and evidence rules. No new grants, storage migrations or reindexing.

## Phases and acceptance criteria

### 1. Characterise the existing responses

- [x] Capture real controller responses using isolated fixtures. Cover private preview, shared list, detail and preview, and the availability of original files versus extracted text. Record how missing, partial and unavailable content is signalled.
- [x] Add failing contract tests for Dashboard reading the wrong envelope, the Admin client calling an unmounted download route and the visual fixture returning preview_content where the shared API returns preview. Include a source longer than the default 500-character preview.

### 2. Consolidate backend behaviour

- [x] Resolve the duplicate getDocumentPreview methods in Controllers/userDocumentController.js (367 and 717). Retain one tested handler for the mounted route. Preserve active-owner checks, existing JSON previews and supported clients. Separate any authorised original-file retrieval from preview generation.
- [x] Share metadata formatting for list, detail and preview in Controllers/documentController.js. Keep displayed IDs, fallback hashes, domain, MIME type, tags, dates and search results consistent. Distinguish stored full text from the amount returned.
- [x] Define a supported Admin download for each available representation. Where an original is unavailable, expose an accurately labelled alternative or a clear unavailable state. Never present truncated text or metadata as the full source.

### 3. Align both interfaces

- [x] Use a common private preview adapter in Dashboard and DocumentWorkspace for nested JSON, preview_image, preview_content and supported blobs. Cancel stale requests and release object URLs.
- [x] Align src/api/documentLibrary.js, KnowledgeBaseAdmin and VisualReviewHarness with the actual shared API. Remove unsupported requests and speculative field fallbacks. Centralise filename sanitisation and download cleanup.
- [x] Consolidate URL, file and manual form resets. A delayed callback cannot close a reopened form, erase a new draft or cause duplicate submissions. Preserve partial URL failure feedback and active search.

## Regression tests

- [x] Compare private previews in both views for PDF image, text fallback, DOCX, image-only, missing file and rapid document switching. Deny anonymous, foreign-owner, inactive and revoked access as applicable.
- [x] Exercise Admin PDF, DOCX, TXT, URL and manual entries. Assert actual bytes or full text, MIME type, filename, permissions, truncation and unavailable-original behaviour. Include failed requests and object URL cleanup.
- [x] Recheck literal search, pagination, final-result deletion, upload within a filter, clear, mixed URL results and cancel/reopen within two seconds. Use fixture writes only.

## Delivery and verification

- [x] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [x] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.

## 2026-12-30 · Review handoff

- [Backend PR 62](https://github.com/jasonlryan/HomeTruth-be/pull/62) from a16af9ff3b610d4d1306e990185bf2baf4a2b912 to 496a558edfe8649a8587b9caccd8baaf4a4e97da
- [Frontend PR 65](https://github.com/jasonlryan/HomeTruth-fe/pull/65) from 6a0942de2036761bd8fea834c7621771043fbfac to b4c084775876d56eaf8f4f9a9dbe90168a9e52ef

### Phase 1
Confirmed the missing shared download route with an HTTP 404. Reproduced the Dashboard envelope failure and the visual mock's missing preview field. The library discards temporary uploads after extraction. A preview defaults to 500 characters. Only complete stored text is offered for download.

### Phase 2
Unified shared metadata without changing search or list pagination. Admin downloads return an identified user's authorised UTF-8 text attachment, with 404 for absent text. Private files retain one active-owner preview handler, PDF first-page image or fallback text, explicit truncation and clear unavailable states. Verified anonymous, wrong-owner, inactive and missing-file cases. No changes to membership grants, schema, storage or indexing.

### Phase 3
Dashboard and DocumentWorkspace share a cancellable preview with object URL cleanup. Admin uses Download text or Text unavailable. Removed speculative PDF generation and the unused jsPDF dependency. Unified immediate form resets, preserved submitted search, and retained failed URL rows with stable IDs on retry.

### Review and regression evidence
Review fixes on the feature branches reject mismatched preview IDs, abort stale downloads, require an identified Admin and validate preview lengths. Rechecked both diffs from clean main. No remaining findings or threads. GitGuardian passed.

- All 346 backend, 387 frontend and 14 script tests passed. Isolated MySQL fixtures included KAN-62, HT-369 and HT-370. Production build passed. Lint had zero errors and the existing popup.jsx chrome warning.
- Chrome on the production build with isolated API routes and MySQL verified Dashboard and Vault DOCX text, PDF image and fallback, image-only and missing-file states. Verified the entire 2,160-character UTF-8 download, literal search, pagination, deletion on the final page, multipart upload and clear. Tested stale responses, failed downloads, duplicate submission, draft reopening and mixed URL retries.
- Round-tripped PDF, DOCX, TXT, manual and URL entries through the shared API. File extraction used real fixtures. URL scraping, PDF image conversion and vector operations used test doubles. No live providers, investor writes or demo restart.

## 2026-12-30 · Completed after main demo verification

- Rechecked both reviewed patches against current main. No unresolved findings or review threads. GitGuardian passed. [Backend PR 62](https://github.com/jasonlryan/HomeTruth-be/pull/62) merged first at ab701d185350fca107d5a590ed8806e8f43068b3, then [frontend PR 65](https://github.com/jasonlryan/HomeTruth-fe/pull/65) at 7ad8d53117c77a92f757ddd05871a9c591d7b549. Both merge trees matched the reviewed heads. No Actions runs listed.
- Repeated the full gate on the merges. All 346 backend, 387 frontend and 14 script tests passed. Production build passed. Lint had zero errors and the existing popup.jsx warning.
- Isolated MySQL and Chrome verified the 2,160-character UTF-8 download, search, paging, final-page deletion, upload, clear and both preview surfaces. PDF, DOCX, TXT, URL and manual entries round-tripped as stored text. URL fetching, PDF image conversion and vector writes used doubles.
- Fast-forwarded both permanent main checkouts and restarted once. Schema and counts matched immediately afterwards. Only guest chat sessions, guest claims and Partner audit counts changed during smoke tests. No demo uploads, deletions, migrations or reseeding.
- Live localhost:3000 returned HTTP 200 with a 1,284-character homepage answer. Maya’s populated Control Centre, repair evidence, allowance and Vault text preview passed. Admin’s Brighton Data Room showed 1,000 addresses. The shared library had zero records. Empty search and clear passed, Admin could not retrieve Maya’s preview and anonymous download was denied.
- All four Partner roles and three insurer roles reached Programme review. Robin also passed. Aggregate suppression and auditor restrictions passed in isolated tests. Automatic approval review blocked an additional live Partner API verification due to potential persistent audit writes. That optional check was not run.
