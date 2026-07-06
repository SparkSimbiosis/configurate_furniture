# MVP Scope

**Status:** Proposed — Requires Owner Approval

## MVP hypothesis

One coherent workflow produces more learning than disconnected CRM, configurator and document features. MVP proves that a public request can become an auditable commercial proposal without losing configuration provenance.

```text
Website submission
→ Lead
→ Qualification
→ Customer + Opportunity + Furniture Project
→ Submitted Configuration Version
→ Frozen Estimate Version
→ Sent Quote Version + PDF
→ Task + Activity Timeline
```

## In scope

### Website

- submission form with consent context;
- server-side validation, rate limiting and pluggable bot challenge;
- caller-provided or server-issued idempotency key;
- stable receipt/reference and safe retry;
- no direct CRM table access.

### CRM

- lead inbox and card;
- independent lead and opportunity statuses;
- customer/contact and furniture project;
- conversion transaction with duplicate review;
- responsible manager and next action;
- task, comment and append-only activity timeline;
- search by safe operational metadata.

### Configurator

- one owner-approved base furniture type;
- width, height, depth, material, shelves and fronts;
- schema-validated draft;
- deterministic preliminary price with clearly labeled assumptions;
- simple derived preview;
- immutable submitted `ConfigurationVersion`;
- no production-ready claim.

### Estimation and quotation

- editable estimate draft and lines;
- separate cost, markup and customer price;
- captured price/catalog inputs;
- freeze into immutable `EstimateVersion`;
- derive `QuoteVersion`, render PDF, hash and store it;
- sent version cannot be edited; revision creates a new version.

### Documents and operational finance

- upload metadata and controlled download;
- generated quote PDF version;
- planned amount and manually confirmed payment facts;
- no fiscal receipt, ledger or tax return.

## Not Now and preserved boundaries

| Excluded | Boundary preserved now |
| --- | --- |
| CNC/G-code | future `EngineeringExport` boundary references approved engineering version; no generator |
| Nesting | future `ManufacturingPlanning` consumes parts, never customer JSON directly |
| Automatic drilling | future operations generated only after machine/profile validation |
| Full inventory/WMS | future Inventory context receives approved demand and owns stock/reservations |
| Official accounting | outbound accounting adapter consumes immutable commercial/payment events |
| Complex production planning | future Production context owns work orders/statuses |
| Supplier portal | future Procurement APIs; Supplier identity stays outside CRM customer model |
| Complex kitchens | versioned templates/components allow composition without new engine |
| Arbitrary CAD geometry | Configurator contract separates intent from engineering representation |
| Mobile CAD | responsive task/read-only UX does not imply CAD editing |
| Microservices | module interfaces/events permit later extraction only with measured need |

## Slice 1 — Intake and qualification

```text
Public form
→ POST /lead-submissions
→ WebsiteSubmission receipt
→ Lead record
→ Manager inbox
→ Convert to Customer + Opportunity + FurnitureProject
→ Activity timeline
```

### User value

No legitimate request is lost or duplicated; a manager can qualify it and create an owned project with full provenance.

### Entities

`WebsiteSubmission`, `Lead`, `LeadSource`, `Customer`, `Contact`, `Opportunity`, `FurnitureProject`, `Task`, `Activity`, `AuditEvent`, `User`.

### API boundary

- `POST /lead-submissions` — public, versioned payload, idempotent;
- `GET /crm/leads` and `GET /crm/leads/{id}` — authenticated/authorized;
- `POST /crm/leads/{id}/qualify`;
- `POST /crm/leads/{id}/convert` — transactional and repeat-safe.

Endpoint names are contract proposals, not code commitments.

### Required screens

- public form and success/duplicate-safe receipt;
- lead inbox;
- lead detail with raw-submission summary, next action and audit timeline;
- conversion review dialog;
- customer/project landing page.

### Validation

- payload size/content type/schema;
- normalized but preserved contact data;
- consent/privacy fields;
- duplicate signals are reviewable, not destructive auto-merge;
- idempotency scope and request hash;
- conversion preconditions and authorization.

### Audit events

`submission.received`, `submission.replayed`, `lead.created`, `lead.assigned`, `lead.status_changed`, `lead.converted`, `customer.created_or_linked`, `project.created`, `task.created`.

### Acceptance

- same idempotency key and same request returns the original receipt;
- same key with different request is rejected;
- one accepted submission produces at most one lead;
- conversion is atomic and cannot create duplicate project paths on retry;
- active lead has owner and next action or explicit waiver;
- unauthorized users cannot read or convert a lead;
- timeline shows actor, time, correlation and transition.

### Tests

- schema/property tests for public payload;
- concurrency/idempotency integration tests;
- authorization matrix;
- transaction rollback tests;
- duplicate-review scenarios;
- E2E happy path and malicious/oversized input.

## Slice 2 — Configuration to quote

```text
FurnitureProject
→ attach submitted ConfigurationVersion
→ create Estimate draft
→ freeze EstimateVersion
→ generate and send QuoteVersion
```

### User value

A manager and estimator can explain exactly which customer intent and price inputs produced the sent offer.

### Entities

`ConfiguratorProject`, `ConfiguratorVersion`, `ConfigurationSnapshot`, `Estimate`, `EstimateVersion`, `EstimateLine`, `Quote`, `QuoteVersion`, `Document`, `DocumentVersion`, `Activity`, `AuditEvent`.

### API boundary

- submit/get configuration versions through Configurator contract;
- create/update/freeze estimate draft;
- generate quote from one frozen estimate;
- issue/send quote and retrieve immutable PDF.

### Required screens

- configuration draft/preview and submit confirmation;
- project configuration version list;
- estimate editor with cost/markup/customer-price visibility rules;
- frozen estimate summary;
- quote preview, send confirmation and version history.

### Validation

- configuration schema and allowed ranges;
- explicit units and versions;
- deterministic calculation fixture;
- money/currency/rounding;
- price snapshot completeness;
- state-transition and permission guards;
- PDF hash/storage integrity.

### Audit events

`configuration.submitted`, `estimate.created`, `estimate.line_changed`, `estimate.frozen`, `quote.generated`, `quote.sent`, `document.stored`, `version.superseded`.

### Acceptance

- submitted configuration bytes/content hash never change;
- estimate references one configuration version;
- freeze rejects invalid/unfinished lines;
- sent quote references one frozen estimate;
- catalog changes do not alter frozen estimate or sent quote;
- revision creates a new version with `parentVersionId` and reason;
- customer-visible PDF hides internal cost/margin.

### Tests

- schema and boundary-value tests for the base item;
- golden deterministic pricing fixtures;
- version/freeze state-machine tests;
- authorization and field-visibility tests;
- PDF rendering contract/hash tests;
- E2E configuration → estimate → sent quote.

## Exit criteria

MVP is complete only when both slices pass security and audit acceptance, the owner has accepted relevant ADRs, and the workflow is demonstrated using one realistic furniture fixture. Feature count alone is not completion.
