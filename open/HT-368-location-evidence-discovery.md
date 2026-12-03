# HT-368 · Assess street-level context and historical land-use evidence

**Priority:** P4 · discovery
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Property address and Evidence source | Link address coordinates and precision to external dataset identity, coverage area, period, attribution and reuse terms. |
| Property fact or Insight / report | Define how an observation relates to a street, route or area. Flag missing spatial and temporal relationships before storing observations against a home. |

## Data flow before UI

1. Assess licensed sources for crime context and historic land use separately. Retain geographic resolution and observation period.
2. Match a synthetic address or route to eligible evidence and return the scope, date and limitations.
3. Design a sourced response only after testing geographic mismatch and absent coverage.

## Acceptance and verification

Distinguish no observations from no coverage. Show that area-level crime or land-use data cannot silently become an assertion about a household or a guarantee about a route.

## Scope boundary

Discovery only. Crime context came from Jeff. Historical land use was raised by Jason.
