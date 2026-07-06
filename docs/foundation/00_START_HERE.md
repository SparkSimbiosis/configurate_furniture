# Foundation Pack: Start Here

**Status:** Proposed — Requires Owner Approval
**Updated:** 2026-07-07
**Current phase:** architecture foundation; application development has not started.

## 1. What is being built

The project is a digital platform for a custom furniture business. It is not just a CRM, and it is not an immediate attempt to build a full ERP/CAD/CAM system. The proposed platform connects public customer intake and simple configuration with managed lead/project workflow, estimate versions, quote versions, documents, tasks and future production/accounting boundaries.

Proposed first end-to-end workflow:

```text
Website Submission
→ Lead
→ Qualification
→ Customer + Furniture Project
→ Configuration Snapshot
→ Estimate Version
→ Quote Version + Document Metadata
→ Task
→ Activity Timeline
```

## 2. Decision status

No architecture decision is owner-accepted yet.

| Status | Meaning in this pack |
| --- | --- |
| Evidence | Directly supported by a source file or verified primary source. |
| Inference | Architecture interpretation derived from evidence. |
| Proposed Decision | Recommended direction; not approved for implementation. |
| Requires Owner Approval | Blocked until explicit owner disposition. |
| Accepted Decision | None in this Foundation Pack. |

## 3. System contours

1. **Public Website** — portfolio, SEO, forms and simple configurator entry. It owns public presentation and does not write internal CRM tables directly.
2. **CRM and Operations Core** — leads, customers, opportunities, furniture projects, tasks, timeline, documents and operational finance facts.
3. **Furniture Configurator** — customer intent, draft/submitted configuration versions and preliminary preview/price.
4. **Engineering Core** — future deterministic rules, computed model, parts, BOM, drawings, nesting and CNC. Not in MVP except for contract boundaries.
5. **External Accounting** — official accounting/tax remains outside the custom core until owner-approved integration.

## 4. Proposed foundation direction

- custom focused core rather than CRM/ERP fork;
- modular monolith before microservices;
- relational workflow state plus schema-validated JSONB configuration versions;
- explicit distinction between customer configuration and engineering specification;
- deterministic calculations before AI;
- immutable versions for submitted/frozen/sent artifacts;
- document/file bytes outside JSON with metadata/hash/access policy in core records;
- one vertical MVP before functional breadth;
- production, procurement, official accounting and CNC are `Not Now`.

## 5. Required reading order

1. [PRODUCT_BRIEF](PRODUCT_BRIEF.md)
2. [RESEARCH_SYNTHESIS](RESEARCH_SYNTHESIS.md)
3. [MVP_SCOPE](MVP_SCOPE.md)
4. [ARCHITECTURE_OPTIONS](../architecture/ARCHITECTURE_OPTIONS.md)
5. [ARCHITECTURE](../architecture/ARCHITECTURE.md)
6. [DOMAIN_MAP](../architecture/DOMAIN_MAP.md)
7. [SOURCE_OF_TRUTH](../architecture/SOURCE_OF_TRUTH.md)
8. [STATUS_MODELS](../architecture/STATUS_MODELS.md)
9. [VERSIONING_SPEC](../architecture/VERSIONING_SPEC.md)
10. [DATA_CONTRACTS](../architecture/DATA_CONTRACTS.md)
11. [UX_PRINCIPLES](../ux/UX_PRINCIPLES.md), [INFORMATION_ARCHITECTURE](../ux/INFORMATION_ARCHITECTURE.md), [CORE_FLOWS](../ux/CORE_FLOWS.md)
12. [SECURITY_BASELINE](../quality/SECURITY_BASELINE.md), [TEST_STRATEGY](../quality/TEST_STRATEGY.md), [ACCEPTANCE_CRITERIA](../quality/ACCEPTANCE_CRITERIA.md), [VALIDATION_GATES](../quality/VALIDATION_GATES.md)
13. [ADR Index](../adr/README.md)
14. [SOURCE_REGISTER](../evidence/SOURCE_REGISTER.md), [FOUNDATION_EVIDENCE_MATRIX](../evidence/FOUNDATION_EVIDENCE_MATRIX.md), [WEAK_EVIDENCE_AND_CONTRADICTIONS](../evidence/WEAK_EVIDENCE_AND_CONTRADICTIONS.md), [DECISION_STATUS_REGISTER](../evidence/DECISION_STATUS_REGISTER.md)
15. [FOUNDATION_VERIFICATION_REPORT](../verification/FOUNDATION_VERIFICATION_REPORT.md)
16. [CURRENT_STATE](CURRENT_STATE.md)

## 6. Owner approval required before implementation

- final frontend/backend stack;
- auth/session strategy;
- any CRM/ERP candidate as foundation;
- official accounting integration;
- production/CNC scope;
- MVP configurator depth and first furniture type;
- paid external services;
- tenancy, role and cost-visibility model;
- jurisdiction, tax, currency, quote/order approval semantics;
- storage provider and retention policy.

## 7. What is in MVP

- idempotent website submission and spam controls;
- lead inbox, qualification and conversion;
- customer, opportunity and furniture project workspace;
- tasks, comments, next action and activity timeline;
- one basic configurable furniture item;
- configuration draft/submitted snapshot and preliminary preview;
- draft/frozen estimate versions;
- sent immutable quote version and generated document metadata;
- file attachment metadata;
- minimal operational payment tracking.

## 8. What is explicitly Not Now

- CNC, G-code, nesting and automatic drilling;
- complex CAD geometry and production-ready automatic generation;
- full BOM/procurement/WMS/MRP;
- official accounting and tax logic;
- microservices/Kubernetes;
- AI-generated engineering dimensions without deterministic validation;
- application code before owner approval of relevant ADRs.

## 9. Next recommended owner gate

Review ADR-001 through ADR-010, answer the blocking questions in [CURRENT_STATE](CURRENT_STATE.md), and freeze the first vertical slice. Only after that should implementation planning begin.
