# HT-366 · Assess address licensing and the claim-your-property flow

**Priority:** P2 · discovery
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Property and Property address | Map properties and property_addresses to a stable licensed address identifier where available. Record source, dataset version, unit/building hierarchy, effective dates and match confidence. |
| Property relationship and claim — mapping decision | property_people represents a person’s relationship. Define claim applicant, verification evidence, status and decision separately from address existence. Flag a claim entity if the existing model cannot retain contested or competing claims. |
| Source licence — mapping decision | Record supplier, permitted retention, display and redistribution, refresh terms, geography, costs and review date per candidate dataset. |

## Data flow before UI

1. Compare OS and Royal Mail terms and coverage. Use the OPDA conversation to clarify Land Registry identifiers, access and permitted uses as a separate source. Record verified answers and outstanding questions.
2. On a licensed or synthetic sample, match, deduplicate and refresh addresses. Handle flats, renumbering and ambiguous matches.
3. Design a claim service that verifies authority before granting access. Only then design address search and claim confirmation.

## Acceptance and verification

Produce a source comparison with dated supplier evidence, sample reconciliation and competing-claim tests. Address search alone must grant no access to people or documents.

## Scope boundary

No purchase, national import or external outreach as part of this ticket. The meeting’s price estimate requires verification.
