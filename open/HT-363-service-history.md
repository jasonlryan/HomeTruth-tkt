# HT-363 · Record service history and request a repeat visit

**Priority:** P1
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Physical home item and Item evidence | Use home_items and home_item_evidence for the identified boiler and its supporting documents. Keep the property ID and item ID together. |
| Maintenance event — planned, physical mapping unconfirmed | Record item, property, work type, provider, scheduled and actual dates, outcome, status and source. Store amount and currency only when evidenced. Retain earlier visits. |
| Task / reminder and contractor | Use property_tasks for the next due date, linking its basis to the event. Reuse the recipient and request design in HT-362 for repeat contact. |

## Data flow before UI

1. Read service evidence or an owner declaration. Save provenance and distinguish a proposed appointment from a completed visit.
2. Append the verified service outcome. Derive a due date only from a recorded interval or explicit owner entry. Use the previous provider to draft a new enquiry.
3. Expose the history and next reminder after the API can reconstruct both from stored records. A confirmed booking needs a recorded confirmation.

## Acceptance and verification

Test two visits on one boiler, a second boiler on the same property, an unknown last-service date, and cancellation. Prove no duplicate reminders and no completion from a quote alone.

## Scope boundary

Automatic scheduling with live suppliers and payments are outside this slice.
