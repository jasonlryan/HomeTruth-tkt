# HT-361 · Deliver the product actions from the Jeff Green review

**Priority:** P1
**Repo:** both
**Created:** 2026-12-03

## Ontology and database first

Use the Admin ontology snapshot (HT-359), the canonical domain model (HT-307), and backend models and migrations on current main. At the start of each child, record the source revision, entities, relationships, physical mapping and outstanding gaps. For each datum identify the owning entity, producer, provenance, readers and lifecycle. Label proposed entities and planned concepts explicitly. Record the smallest justified extension in the ontology and domain model before depending on it in an API or interface.

## Delivery sequence

The partner walkthrough can proceed alongside quote design. Start the homeowner flow with the saved survey passage. Service history can reuse the quote recipient design. The remaining discovery items deliver evidence and a go/no-go decision before UI implementation.

- [362 · Request a contractor quote from a survey follow-up](HT-362-survey-to-contractor-quote.md)
- [363 · Record service history and request a repeat visit](HT-363-service-history.md)
- [364 · Design a homeowner project brief](HT-364-home-project-brief.md)
- [365 · Record an incident, its cause and supporting evidence](HT-365-incident-evidence.md)
- [366 · Assess address licensing and the claim-your-property flow](HT-366-address-claim-discovery.md)
- [367 · Assess whether improvement value can be estimated](HT-367-improvement-value-discovery.md)
- [368 · Assess street-level context and historical land-use evidence](HT-368-location-evidence-discovery.md)
- [331 · Build the partner programme evidence dashboard](HT-331-partner-programme-evidence-dashboard.md)
- [339 · Validate the first personal-agent connection and platform rollout](HT-339-personal-agent-platform-pilot.md)

## Acceptance

For each implementation slice, review the data flow and access boundaries first, then verify migrations where needed, read/write service contracts, failure cases and synthetic fixtures. Connect the UI after the API proves the journey. Keep demo and working databases on the same migration chain. Record implementation and verification evidence in the owning child. Discovery acceptance is a documented feasibility or modelling decision.

The meeting recording and Monty follow-up are commercial correspondence. Freemium and contractor commission were hypotheses. Neither pricing nor payment processing is a dependency for proving the quote flow.
