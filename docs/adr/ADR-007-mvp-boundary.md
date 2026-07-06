# ADR-007 — MVP boundary and Not Now

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The source set contains broad platform ambition, but no implementation, no user interviews, no fixture and no production validation. MVP needs one useful vertical slice without pulling in full ERP/CAD/CAM scope.

## Evidence

- CRM PDF pp. 13-14 proposes staged delivery and separates future complexity.
- `Project Data Model Specification.txt`, §§20-21, recommends phased development from a parametric carcass toward visualization/manufacturing.
- User constraints prohibit application code, DB work and premature implementation in this task.

## Proposed Decision

MVP validates one end-to-end workflow: public submission → lead → project → simple configuration → estimate → quote → follow-up/timeline. Production, procurement, official accounting, complex CAD/CAM and CNC are `Not Now`.

## Rejected Alternatives

- **Broad CRM/ERP clone:** rejected because it diffuses validation.
- **Configurator-only prototype:** rejected because the business value is the linked operational flow.
- **Manufacturing-first MVP:** rejected because source evidence and fixtures are insufficient.

## Consequences

- First implementation planning should focus on Slice 1 intake/qualification and Slice 2 configuration-to-quote.
- Future contexts retain explicit boundaries and IDs but are not implemented.
- Owner must name the first furniture type before implementation.

## Owner approval required

- MVP furniture category;
- exact scope depth for configurator;
- business success metrics;
- current website integration target.
