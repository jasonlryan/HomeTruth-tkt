# HT-362 · Request a contractor quote from a survey follow-up

**Priority:** P1
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Property, Property relationship, Task / reminder | Reuse properties, property_people and property_tasks. Require the originating task, property and authorised requester. |
| Document, Property document and Evidence source | Resolve the existing saved passage through the task. Capture the approved excerpt, document reference and page, with its source version or digest. |
| Quote request and recipient — ontology gap | Propose request ID, scope, originating task, author, revision, status and timestamps. Each recipient needs a contractor identity or homeowner-supplied contact, delivery channel and per-recipient status. Service Provider / Contractor is deferred in the domain model. A contact alone grants no property access. |
| Approval, delivery and quote response — mapping required | Bind approval to recipient, request revision and selected evidence. Record delivery attempt and deduplication key. Associate each reply with its recipient and request, price, currency, VAT basis, validity and evidence document where available. |

## Data flow before UI

1. Resolve Maya’s property permissions and the saved gutter passage. Persist a draft from the finding, retaining the uncertainty about the cause of the staining.
2. Let Maya review the scope, recipient and excerpt. Record approval of that exact revision. A change to recipient, evidence or scope requires fresh approval.
3. Dispatch the approved request once, retain failures for safe retry, and associate the returned quote with the request. Only then expose Get a quote and the request history in the Control centre.

## Acceptance and verification

Using synthetic fixtures, prove draft → approval → dispatch → reply through the service/API. Verify a repeated submission sends once, a changed draft cannot use old approval, cross-property reads fail, and a received quote never marks work completed. Rehearse with a simulated contractor.

## Scope boundary

First slice covers a saved contact and one recipient. Marketplace rankings, payments and contractor booking are separate decisions.
