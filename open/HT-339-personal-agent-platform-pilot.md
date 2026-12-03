# HT-339: Validate the first personal-agent connection and platform rollout

**Priority:** P1
**Repo:** backend / frontend / docs
**Created:** 2026-10-25
**Status:** Planned, not implemented

## Objective

Prove the first OpenAI/ChatGPT Dots connection on intended accounts before announcing availability or adding other platforms.

## Scope

Account/surface/region eligibility; private pilot; approval/publication requirements; evidence-backed homeowner task; support and commercial measures.

## Out Of Scope

Guaranteed platform approvals, multi-platform availability by inference, scheme membership by inference, and unapproved production sharing.

## Implementation Workstreams

1. Agree and record the bounded contract and unresolved external decisions.
2. Implement on a ticket-named feature branch only after its contract is accepted.
3. Complete focused and dependency-path validation, base-branch review/fixes and one PR per implementation repository.

## Acceptance Criteria

- [ ] Named pilot owner, payer, participant consent and success thresholds.
- [ ] First platform answers the agreed task with sources and unknowns.
- [ ] Revocation and second-user denial pass end to end. Subsequent tool and evidence-link requests fail after revocation despite an otherwise valid token.
- [ ] While the token is valid and the grant is active and unexpired, remove the granting user's access to Home A. Repeating the formerly successful tool read and evidence request must fail. Restore access only through the normal authorised flow; separately test loss of document access.
- [ ] Consent explains that HomeTruth can deny future reads but cannot retract information already exported to the provider.
- [ ] Each later platform has a separate compatibility and release decision.
- [ ] Website availability changes only after recorded deployment and approval evidence.

## Required Verification

Exact-account end-to-end task, unsupported action, denial/revocation and failure/recovery; useful-answer/return-use/cost measures; target-environment rehearsal.

## Dependencies And Decisions

HT-335 plan: `hometruth DOCS/docs/product/personal-agent-opda-delivery-plan.md`. Follow the workstream sequence and external approval gates there. No technical owner, budget or delivery date is assumed.

## HT-FLOW-005 database requirements

**Reuse.** Use the HT-337 grant and HT-338 evidence-backed response to exercise a named provider on its actual surface.

**Missing or required.** Record the tested operation, provider surface, cohort or region, validation evidence and release decision. A successful private test establishes eligibility for that cohort only.

**Decision needed.** Who owns provider eligibility, approval and withdrawal, and where should those decisions be maintained?

This records planning requirements only. Connect your agent remains on the roadmap.

## Jeff Green follow-up · 3 December 2026

**Ontology and database.** Start with Person / account, Property relationship, scoped evidence, and the planned Delegated agent grant. Use HT-337 and HT-338 for authority and read access. The grant needs owner, eligible property, permitted operations, expiry and revocation. Record provider, client surface, eligibility, validation date and supporting evidence for each platform. Flag any missing grant, client-registration or audit mapping.

**Data flow.** Verify official platform requirements for OpenAI, Meta and Gemini independently → document feasibility → use the first pilot surface already selected by this ticket → resolve owner grant on every request → authorise retrieval → emit the allowed response and an audit record. Test revocation before designing connection controls.

**Acceptance.** Provide a platform-specific evidence matrix and demonstrate one permitted read, one cross-property denial and one revoked grant on the selected pilot. Other providers remain discovery candidates. Registration, publication and vendor outreach require separate execution.
