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

- [ ] Capture real controller responses using isolated fixtures. Cover private preview, shared list, detail and preview, and the availability of original files versus extracted text. Record how missing, partial and unavailable content is signalled.
- [ ] Add failing contract tests for Dashboard reading the wrong envelope, the Admin client calling an unmounted download route and the visual fixture returning preview_content where the shared API returns preview. Include a source longer than the default 500-character preview.

### 2. Consolidate backend behaviour

- [ ] Resolve the duplicate getDocumentPreview methods in Controllers/userDocumentController.js (367 and 717). Retain one tested handler for the mounted route. Preserve active-owner checks, existing JSON previews and supported clients. Separate any authorised original-file retrieval from preview generation.
- [ ] Share metadata formatting for list, detail and preview in Controllers/documentController.js. Keep displayed IDs, fallback hashes, domain, MIME type, tags, dates and search results consistent. Distinguish stored full text from the amount returned.
- [ ] Define a supported Admin download for each available representation. Where an original is unavailable, expose an accurately labelled alternative or a clear unavailable state. Never present truncated text or metadata as the full source.

### 3. Align both interfaces

- [ ] Use a common private preview adapter in Dashboard and DocumentWorkspace for nested JSON, preview_image, preview_content and supported blobs. Cancel stale requests and release object URLs.
- [ ] Align src/api/documentLibrary.js, KnowledgeBaseAdmin and VisualReviewHarness with the actual shared API. Remove unsupported requests and speculative field fallbacks. Centralise filename sanitisation and download cleanup.
- [ ] Consolidate URL, file and manual form resets. A delayed callback cannot close a reopened form, erase a new draft or cause duplicate submissions. Preserve partial URL failure feedback and active search.

## Regression tests

- [ ] Compare private previews in both views for PDF image, text fallback, DOCX, image-only, missing file and rapid document switching. Deny anonymous, foreign-owner, inactive and revoked access as applicable.
- [ ] Exercise Admin PDF, DOCX, TXT, URL and manual entries. Assert actual bytes or full text, MIME type, filename, permissions, truncation and unavailable-original behaviour. Include failed requests and object URL cleanup.
- [ ] Recheck literal search, pagination, final-result deletion, upload within a filter, clear, mixed URL results and cancel/reopen within two seconds. Use fixture writes only.

## Delivery and verification

- [ ] Implement in isolated worktrees with separate fixtures, databases and ports. Keep the permanent demo and investor volumes untouched during development. Review each phase and record test evidence and outstanding decisions.
- [ ] Run affected suites, lint and production build. Repeat the PR review and fix loop against current main. For an authorised cutover, merge backend first where applicable, fast-forward the permanent checkouts and coordinate one restart. Verify a live homepage answer, Maya’s populated Control Centre, Admin’s Brighton Data Room and Partner logins with aggregate-only reporting on localhost:3000 before closure.

## Implementation Log

### 2026-12-30
- Planning only. Based on the read-only review of backend a16af9f and frontend 6a0942d. No implementation or regression runs in this update.
