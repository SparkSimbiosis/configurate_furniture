# ADR-001 — Product boundaries and foundation strategy

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The sources describe a furniture business platform spanning public intake, CRM, project/configuration, estimates, quotes, documents, tasks and later production/accounting-adjacent work. They do not provide evidence that a third-party CRM/ERP can be used as the direct code foundation for the configurator/engineering core.

## Evidence

- CRM PDF pp. 4-10 separates leads, customers, projects, estimates, quotes, BOM/procurement, documents and tasks.
- `Project Data Model Specification.txt`, §§5-6 and §15, separates configuration, computed engineering model and production outputs.
- External repository checks show useful references, but no verified drop-in furniture configurator foundation.

## Proposed Decision

Build a focused custom core for the furniture workflow and keep third-party CRM/ERP products as references or future bounded integrations, not as the foundation codebase.

## Rejected Alternatives

- **ERP-first foundation:** rejected for MVP because manufacturing/accounting breadth does not prove configurator fit.
- **CRM fork foundation:** rejected because sales primitives do not solve deterministic configuration/versioning.
- **No-code/low-code foundation:** rejected for core architecture because engineering/versioning constraints exceed evidence.

## Consequences

- The project must implement some commodity CRM workflow itself.
- Architecture can preserve domain-specific configuration/versioning semantics.
- Future ERP/accounting integration remains possible through adapters.

## Owner approval required

- final foundation strategy;
- whether ERP/MRP needs to arrive early enough to change this decision;
- budget/timeline tolerance for custom core.
