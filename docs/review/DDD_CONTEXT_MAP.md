# DDD Context Map

**Status:** Reference context-map draft aligned with [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md).
**Purpose:** prepare the modular-monolith context map for Slice 1 and later MVP slices.
**Note:** This document is not application code and does not authorize implementation.

## Accepted context direction

The platform is one modular monolith with explicit bounded contexts. Contexts are modules of one product, not separate products.

```text
Website
    |
    v
Website Adapter
    |
    v
Canonical Submission
    |
    v
Intake
    |
    v
CRM
    |----------> Timeline
    |----------> Tasks
    |----------> Customers
    v
Furniture Projects
    |
    v
Configurator
    |
    v
Pricing
    |
    v
Quotes
    |
    v
Documents
    |
    v
Production
```

Production is a future context. Accounting remains outside the core and integrates later through adapters.

## Context catalog

| Context | Responsibility | Slice 1 status |
| --- | --- | --- |
| Website | Public forms and customer-facing entry points. | Existing/public side only; internal model hidden. |
| Website Adapter | Converts website payload into platform canonical submission. | In scope as boundary/contract. |
| Intake | Receives canonical submissions, idempotency, dedupe signals, lead creation. | In scope. |
| CRM | Lead inbox, qualification, conversion and opportunity coordination. | In scope. |
| Customers | Customer/contact records created or linked during conversion. | In scope. |
| Furniture Projects | Project workspace created from qualified intake. | In scope as initial project shell. |
| Timeline | Immutable business event view and activity history. | In scope. |
| Tasks | Next action and operational follow-up. | In scope. |
| Configurator | Versioned configuration model for wardrobes/custom cabinets. | Deferred until after Slice 1. |
| Pricing | Approximate pricing and later estimate policy. | Deferred until after Slice 1. |
| Quotes | Customer-facing commercial artifacts. | Deferred until after Slice 1. |
| Documents | Document metadata and abstract storage boundary. | Deferred unless needed for Slice 1 receipt. |
| Production | Derived production artifacts, future BOM/CNC/workflow. | Not Now. |
| Accounting Adapter | Future integration with official accounting. | Out of core. |

## Relationship map

| Upstream | Downstream | Relationship | Contract |
| --- | --- | --- | --- |
| Website | Website Adapter | Anti-corruption layer | raw website payload -> canonical submission |
| Website Adapter | Intake | Published language | `CanonicalSubmission` |
| Intake | CRM | Customer-supplier | `LeadIntakeAccepted` / lead creation command |
| CRM | Customers | Shared identity reference | customer/contact link |
| CRM | Furniture Projects | Customer-supplier | conversion command creates project shell |
| CRM | Timeline | Published events | immutable business events |
| CRM | Tasks | Customer-supplier | next action task command |
| Furniture Projects | Configurator | Customer-supplier | project attaches configuration version |
| Configurator | Pricing | Customer-supplier | configuration version for approximate price/estimate |
| Pricing | Quotes | Customer-supplier | approved/frozen price basis for quote |
| Quotes | Documents | Customer-supplier | document version metadata/storage reference |
| Configurator | Production | Customer-supplier, future | approved configuration/engineering version |
| Core | Accounting Adapter | Anti-corruption layer, future | immutable commercial/payment events |

## Slice 1 context map

```text
Website
-> Website Adapter
-> Canonical Submission
-> Intake
-> CRM
-> Customers
-> Furniture Projects
-> Timeline
-> Tasks
```

Slice 1 should not introduce Configurator, Pricing, Quotes, Production or Accounting modules beyond named future boundaries.

## Immutable business event principle

Accepted owner principle:

```text
All business events are immutable.
Current state is always derived from event history.
Approved business artifacts are never modified in place.
```

Planning interpretation:

- each business transition emits an immutable event;
- current views such as Lead Inbox, Project status and Task list are projections/materialized state derived from events;
- projections may be stored for query efficiency, but the event history remains the authority for audit and reconstruction;
- approved artifacts are superseded by new revisions, not edited in place.

## Initial Slice 1 events

- `CanonicalSubmissionReceived`
- `LeadIntakeAccepted`
- `LeadIntakeRejected`
- `LeadCreated`
- `LeadAssigned`
- `LeadQualified`
- `LeadDisqualified`
- `LeadConverted`
- `CustomerCreated`
- `CustomerLinked`
- `OpportunityCreated`
- `FurnitureProjectCreated`
- `TaskCreated`
- `TaskCompleted`

## Open planning cautions

- Do not turn this into a full event-sourcing implementation plan until the implementation task is authorized.
- Do not expose the internal canonical submission model to the public website.
- Do not let Timeline become a generic logging sink; it should show business events.
- Do not add Configurator/Pricing/Quote modules to Slice 1 unless owner explicitly expands scope.
