# ADR-009 — External accounting boundary

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The platform needs operational payment facts and commercial documents, but statutory accounting and tax filing are legally sensitive and under-evidenced in the source set.

## Evidence

- CRM PDF pp. 8-10 distinguishes documents, payment tracking, tasks and future/accounting-adjacent workflows.
- The task constraints explicitly block accounting integrations without owner approval.
- No current accounting system, jurisdiction, currency or tax policy was supplied.

## Proposed Decision

Keep official accounting outside the custom core. The core may hold operational payment status and immutable commercial evidence, then later export/integrate through explicit adapters after owner approval.

## Rejected Alternatives

- **Build official accounting into MVP:** rejected due to legal and evidence gaps.
- **Two-way accounting sync by default:** rejected because it risks hidden write paths and reconciliation complexity.
- **Pick a paid accounting service now:** rejected because external paid services require owner approval.

## Consequences

- MVP can track operational payment facts but not act as statutory ledger.
- Accounting adapter contracts should consume immutable commercial/payment facts.
- Jurisdiction and tax policy remain blocking questions.

## Owner approval required

- jurisdiction and tax rules;
- target accounting system;
- export/integration direction;
- payment provider, if any.
