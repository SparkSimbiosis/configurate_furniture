# Target Architecture

**Status:** Proposed — Requires Owner Approval

## Decision summary

Build a focused digital platform as a **custom modular monolith** with:

- explicit bounded contexts;
- one deployable application and a proposed transactional PostgreSQL database for MVP;
- schema-validated JSONB for versioned configuration documents;
- object/file storage behind an abstraction;
- synchronous module calls for required invariants and post-commit domain events for reactions;
- external official accounting and future specialist systems behind adapters.

No application framework, cloud provider, database product/version or object-storage product is owner-accepted by this document. The PostgreSQL direction is a proposed architecture recommendation; see [ADR-003](../adr/ADR-003-data-storage-strategy.md) and [Decision Status Register](../evidence/DECISION_STATUS_REGISTER.md).

## System context

```mermaid
flowchart LR
    Visitor["Visitor / Customer"] --> Website["Public Website"]
    Manager["Manager / Estimator"] --> Core["CRM + Operations Core"]
    Website -->|"Versioned submission/configuration contracts"| Core
    Core --> Config["Configurator module"]
    Config -->|"Submitted ConfigurationVersion"| Core
    Core --> Files["File storage abstraction"]
    Core -.->|"Future approved engineering input"| Engineering["Engineering Core"]
    Engineering -.-> BOM["BOM / Production / Procurement"]
    Core -.->|"Explicit export/events"| Accounting["External official accounting"]
```

## Architectural shape

### One deployable, real modules

MVP modules share a process and database transaction manager, but modules:

- own their domain entities and invariants;
- expose application services/contracts;
- do not import another module's persistence internals;
- publish named domain events after successful state change;
- may be extracted only after measured operational/organizational need.

Database schemas or repository ownership may enforce boundaries later; separate network services are not required.

### Transaction strategy

Use one ACID transaction for:

- accepting an idempotent submission;
- converting a lead into linked customer/opportunity/project records;
- freezing a version and recording its audit event;
- issuing a quote and binding its immutable document metadata.

Side effects such as email or PDF rendering may be queued after commit. An outbox pattern is preferred when reliable asynchronous delivery becomes necessary. A generic event bus is not required for Slice 1.

### Data strategy

- relational records: identities, relationships, statuses, ownership, money, tasks, audit metadata;
- JSONB documents: validated configuration version content and limited external payload receipts;
- object/file storage: binary uploads and generated PDF bytes;
- hashes: integrity/deduplication evidence, not authentication;
- generated/derived data: cache or versioned output with provenance, never an unqualified primary truth.

## Module responsibilities

| Module | Owns | Must not own |
| --- | --- | --- |
| Website Intake | submission receipt, idempotency record, source metadata | lead pipeline, customer master |
| Lead Management | lead qualification and assignment | customer/project delivery status |
| CRM Core | customer, contact, opportunity | configuration content, BOM |
| Furniture Projects | project workspace and coordination | opportunity status, production routing |
| Configurator | drafts and submitted configuration versions | CRM contacts, production approval |
| Catalog | versioned material/hardware/pricing references | estimate history |
| Estimation | estimate drafts/versions and cost policy application | customer-facing document lifecycle |
| Quotation | quote versions and issue/approval evidence | internal mutable price catalogs |
| Documents | metadata, version, hash, access policy | arbitrary domain status |
| Tasks/Notifications | tasks, reminders and delivery preferences | source business transition |
| Finance Light | payment plan and operational payment facts | statutory ledger/tax filing |
| Engineering Core | future rules, computed model and engineering approval | sales qualification |
| Procurement/Production | future demand, supply and work execution | customer configuration drafts |

## Integration rules

1. Website, CRM and Configurator exchange versioned contracts, never direct table writes.
2. A public submission is stored/accepted before lead creation; repeated delivery is safe.
3. Every downstream version stores upstream version IDs and content hashes.
4. A customer configuration is not passed to production without engineering review.
5. External callbacks are authenticated, replay-safe and auditable.
6. Accounting integrations consume explicit immutable commercial/payment facts; they do not become a hidden write path into core records.

## Critical principles disposition

The whole document remains `Proposed`. The dispositions below describe how the
source material is interpreted inside this proposed baseline; they are not owner
acceptance and they do not authorize implementation.

| # | Principle | Disposition | Reason | Consequence |
| ---: | --- | --- | --- | --- |
| 1 | Modular monolith before microservices | Proposed | scope needs local transactions, not network autonomy | one deployable; dependency boundaries required |
| 2 | PostgreSQL for transactional data | Proposed | relational integrity plus JSONB | provider/version selected later |
| 3 | JSONB for versioned configuration documents | Modified | only schema-validated immutable versions, not all state | queryable metadata remains relational |
| 4 | Engineering configuration separated from CRM records | Proposed | ownership and lifecycles differ | explicit version references |
| 5 | Generated data is not primary source of truth | Modified | approved generated documents/BOM can be operational baselines, but retain provenance | source inputs/rules/catalog remain traceable |
| 6 | Deterministic calculations before AI | Proposed | reproducibility and safety | AI cannot approve engineering output |
| 7 | Draft and approved versions separated | Proposed | prevents silent changes | copy-on-write versions |
| 8 | Approved commercial/engineering documents immutable | Proposed | audit/legal consistency | corrections create superseding versions/events |
| 9 | Visual scene derived from engineering model | Modified | MVP preview may derive from customer configuration; production visualization derives from engineering model | preview must be labeled non-production |
| 10 | Official accounting outside custom CRM | Proposed; Requires Owner Approval for real integration | legal complexity and duplicate ledgers | explicit adapter boundary |
| 11 | Customer configuration is not production-ready | Proposed | missing engineering constraints | mandatory review/approval transition |
| 12 | Website, CRM, Configurator share contracts, not internal tables | Proposed | independent ownership and safer change | API/schema compatibility discipline |
| 13 | Every public submission idempotent | Proposed | retries/duplicates are expected | key + request hash + transactional uniqueness |
| 14 | Every critical change auditable | Proposed | commercial/security accountability | append-only audit events with actor/correlation |
| 15 | MVP validates one end-to-end workflow | Proposed | reduces breadth risk | no unrelated feature expansion |

## Internal event examples

- `SubmissionAccepted`
- `LeadQualified`
- `LeadConverted`
- `ConfigurationSubmitted`
- `EstimateFrozen`
- `QuoteIssued`
- `PaymentConfirmed`

Events describe facts after invariants pass. They are not commands and must carry IDs, version, time, actor/service and correlation ID. Sensitive content is referenced, not copied wholesale.

## Security boundary

Public intake is a separate trust zone from authenticated operations. Authorization is enforced in application services and data access, not only UI. Cost/margin, PII, document downloads and state transitions require explicit policy checks. See [SECURITY_BASELINE](../quality/SECURITY_BASELINE.md).

## Evolution path

1. Slice 1 intake/qualification.
2. Slice 2 configuration/estimate/quote.
3. Catalog governance and engineering review.
4. Approved engineering version and BOM.
5. Procurement/inventory-light and job costing.
6. Production outputs only after deterministic fixtures and manufacturing validation.

Extraction into services is allowed only with evidence: independent scaling, availability, regulatory isolation, ownership or release cadence.

## Known constraints and risks

- no real business fixture or current-site code was supplied;
- framework, hosting and storage provider remain open;
- no license/security audit of future dependencies has been completed;
- owner must approve ADRs and permission/auth decisions;
- schedule and cost cannot be inferred from the source report.
