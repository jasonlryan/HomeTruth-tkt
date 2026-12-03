# HT-365 · Record an incident, its cause and supporting evidence

**Priority:** P3 · discovery
**Repo:** both
**Created:** 2026-12-03
**Source:** Jeff Green review, 27 November 2026 · [delivery sequence](HT-361-jeff-product-actions.md)

## Ontology and database

| Entity or relationship | Required data and physical mapping |
|---|---|
| Property, Property fact, Evidence source, Property document | Reuse properties, property_facts, evidence_sources and property_documents for subject, dated assertions, source and evidence. |
| Incident and cause — mapping decision | Test whether existing facts can group an occurrence, affected area, date window, reported cause, author, confidence, correction history and linked documents. Flag a new incident entity if grouping or chronology cannot be represented. |

## Data flow before UI

1. Capture the homeowner’s account of flooding. Record occurrence and attributed cause as separate assertions.
2. Attach the water provider’s evidence, retain unresolved or disputed assertions and preserve later corrections.
3. Produce an owner-readable account from authorised records. Design recipient-specific sharing separately before allowing disclosure.

## Acceptance and verification

Use a street-main leak fixture. Prove that a documented flood can have an unknown or disputed cause and that the source for each assertion remains retrievable.

## Scope boundary

Discovery only. Insurance pricing and underwriting decisions are outside scope.
