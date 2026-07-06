# Decision Status Register

**Status:** Working decision ledger for owner review.

## Accepted Decision

None.

No architecture, stack, auth, integration, production/CNC or implementation decision is accepted by the owner in this Foundation Pack.

## Proposed Decision

| ID | Proposed decision | Evidence IDs | ADR |
| --- | --- | --- | --- |
| PD-001 | Use custom focused core rather than third-party CRM/ERP foundation. | E-013, E-018, E-022 | ADR-001 |
| PD-002 | Start with modular monolith, not microservices. | E-018 | ADR-002 |
| PD-003 | Use relational state plus schema-validated JSONB configuration versions. | E-001, E-002, E-007 | ADR-003 |
| PD-004 | Treat customer configuration as sales/configuration artifact, not engineering spec. | E-003, E-011, E-012 | ADR-004 |
| PD-005 | Use copy-on-write immutable versions for submitted/frozen/sent artifacts. | E-006, E-010 | ADR-005 |
| PD-006 | Separate estimate, quote and future order/contract evidence. | E-014 | ADR-006 |
| PD-007 | MVP is one vertical workflow; production/accounting/CNC are Not Now. | E-011, E-012, E-015 | ADR-007 |
| PD-008 | Store file bytes outside core JSON/database blobs behind a storage abstraction. | E-008 | ADR-008 |
| PD-009 | Keep official accounting outside custom core. | E-021 | ADR-009 |
| PD-010 | Adopt security baseline now; defer auth/session mechanism. | E-020 | ADR-010 |

## Requires Owner Approval

| ID | Decision | Why blocked |
| --- | --- | --- |
| ROA-001 | Final frontend/backend framework stack | Evidence is insufficient and team/hosting constraints are missing. |
| ROA-002 | Auth/session strategy | Threat model and owner access policy are missing. |
| ROA-003 | CRM/ERP candidate as foundation | Current evidence rejects this; changing it requires separate evaluation. |
| ROA-004 | Accounting integration | Legal/tax/system target unknown. |
| ROA-005 | Production/CNC scope | Manufacturing validation and fixtures absent. |
| ROA-006 | MVP configurator depth | Furniture type, formulas and catalog fixture absent. |
| ROA-007 | External paid services | Explicit approval required. |
| ROA-008 | Role/cost visibility | Business policy missing. |
| ROA-009 | Customer approval/legal semantics | Jurisdiction and terms absent. |
| ROA-010 | Storage provider | Hosting and retention policy missing. |

## Rejected alternatives

| ID | Alternative | Reason | Revisit trigger |
| --- | --- | --- | --- |
| RA-001 | Fork full CRM/ERP as foundation | No evidence of lower cost/furniture-core fit; license/integration risk. | ERP/MRP becomes dominant first milestone and POC proves fit. |
| RA-002 | Microservices first | No scale/team evidence; adds distributed failure modes. | Separate teams, scale, isolation or release cadence appears. |
| RA-003 | One unvalidated project JSON for all state | Violates data spec prohibitions and workflow needs. | None for MVP. |
| RA-004 | Production-ready customer configurator in MVP | No manufacturing validation evidence. | Engineering fixture and validation suite exist. |
| RA-005 | JWT-cookie auth accepted now | Mechanism under-evidenced. | Owner-approved threat model chooses it. |
| RA-006 | Official accounting inside custom core | Legal/tax complexity and missing jurisdiction. | Owner explicitly scopes accounting module with legal review. |
