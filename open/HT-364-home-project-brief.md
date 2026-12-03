# HT-364 · Design a homeowner project brief

**Priority:** P3 · discovery
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Property and Property relationship | Attach homeowner-authored plans to an accessible property using properties and property_people. |
| Project — candidate ontology gap | Identify owner, title, scope, target window, budget and currency, status and revision. Check whether an existing task can represent a simple intent and where a durable project becomes necessary. |
| Tasks, requests and evidence | Define membership links for milestones, multiple quote requests and accepted evidence. Keep budget, quoted price and evidenced spend separate. |

## Data flow before UI

1. Capture a patio or loft idea as a draft. Record unknown dates and budgets explicitly.
2. Turn an agreed brief revision into a quote request using HT-362. Preserve the brief and linked replies across revisions.
3. Design a project list only after the data model can reconstruct a project with two quotes and a changed budget.

## Acceptance and verification

Deliver an entity decision, relationship diagram and fixture for a project with two suppliers. Show which amounts can be compared and who can read them.

## Scope boundary

Discovery only. Delivery and marketplace features require a later implementation decision.
