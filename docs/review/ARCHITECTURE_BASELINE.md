# Architecture Baseline

**Status:** Authoritative planning baseline together with [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md).
**Date:** 2026-07-07
**Scope:** planning baseline for Slice 1 and later MVP slices.
**Implementation status:** Not authorized for code, database migrations, deployment or commit by this document.

## Authority model

Authoritative for planning:

1. [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md) — direct owner decisions.
2. This document — consolidated architecture baseline derived from those decisions.

Reference only:

- [OWNER_DECISION_PACK](OWNER_DECISION_PACK.md) — rationale and options before owner acceptance.
- [DECISION_MATRIX](DECISION_MATRIX.md) — compact index/status table.
- [SLICE_1_PROPOSAL](SLICE_1_PROPOSAL.md) — detailed Slice 1 planning proposal.
- [DDD_CONTEXT_MAP](DDD_CONTEXT_MAP.md) — expanded context-map draft.
- [OWNER_RESPONSE_TEMPLATE](OWNER_RESPONSE_TEMPLATE.md) — historical response template.

If reference documents conflict with this baseline or `OWNER_DECISIONS_ACCEPTED`, the accepted owner decisions and this baseline win.

## Baseline decisions

| Area | Baseline |
| --- | --- |
| Product boundary | One platform with explicit modules. |
| Foundation | Focused custom core around furniture workflow. |
| Architecture style | Modular monolith first. |
| Persistence | Hybrid logical persistence: relational workflow/operations plus immutable versioned snapshots. |
| Configurator truth | Versioned Configuration Model is the source of truth for the furniture item/configuration intent. |
| Production artifacts | Production documents are derived artifacts and are never edited in place after approval. |
| Versioning | Significant versions become immutable snapshots. |
| Estimate/quote | Approved business artifacts are immutable; changes create revisions. |
| File storage | Abstract storage interface; local MVP storage allowed, adapters later. |
| Accounting | Official accounting is out of core. |
| Roles | Owner + Manager for Slice 1; full RBAC later. |
| Customer account | No customer account in MVP Slice 1. |
| MVP furniture direction | Wardrobes / custom cabinets. |
| Visualization | Simple previews only. |
| Pricing | Approximate pricing only until estimate rules are approved. |
| Jurisdiction | Single jurisdiction. |

## Event and state principle

Accepted owner principle:

```text
All business events are immutable.
Current state is always derived from event history.
Approved business artifacts are never modified in place.
```

Planning interpretation:

- business events are append-only;
- current state is a projection/materialized view of event history;
- approved artifacts are superseded by new revisions, not edited;
- Slice 1 may implement this as an append-only business event log plus projections; full event-sourcing infrastructure is not automatically authorized.

## Modular-monolith context baseline

```text
Website
-> Website Adapter
-> Canonical Submission
-> Intake
-> CRM
-> Customers
-> Opportunity
-> Furniture Projects
-> Timeline
-> Tasks
-> Configurator
-> Pricing
-> Quotes
-> Documents
-> Production
```

Context boundaries:

- Website does not know the internal model.
- Website Adapter converts website payloads into canonical submissions.
- Intake owns idempotency, canonical submission acceptance and lead creation boundary.
- CRM owns lead inbox, qualification and conversion workflow.
- Timeline displays immutable business events, not arbitrary logs.
- Tasks own next-action follow-up.
- Configurator/Pricing/Quotes/Documents/Production are outside Slice 1 except as named future modules.
- Accounting is out of core and integrates later through adapters.

## Approved Slice 1 baseline

```text
Website
-> Website Adapter
-> Canonical Submission
-> Lead Intake
-> Lead Inbox
-> Customer
-> Opportunity
-> Furniture Project
-> Timeline
-> Tasks
```

Slice 1 validates the operational intake backbone. It must not include:

- configurator UI;
- pricing/estimate engine;
- quote/PDF generation;
- customer accounts;
- official accounting;
- production/CNC/BOM;
- paid external services;
- full RBAC.

## Slice 1 minimum entities

- `WebsiteSubmission`
- `CanonicalSubmission`
- `LeadIntake`
- `Lead`
- `Customer`
- `Contact`
- `Opportunity`
- `FurnitureProject`
- `TimelineEvent`
- `Task`
- `User`

Names are planning names, not implementation classes or database tables.

## Slice 1 minimum events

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

## Remaining planning questions before implementation

These do not reopen the accepted architecture baseline, but they block implementation planning:

1. exact website adapter shape;
2. canonical submission fields;
3. identity/session implementation for Owner + Manager;
4. event-history implementation level: append-only event log plus projections or fuller event-sourcing pattern;
5. minimal validation/spam controls for website submissions;
6. first development/runtime stack decision, if implementation is authorized later.

## Non-authorized work

This baseline does not authorize:

- application code;
- database schema or migrations;
- dependency installation;
- deployment;
- merge, rebase or push;
- paid providers;
- accounting integration;
- production/CNC implementation;
- changing ADR statuses in canonical ADR files without a separate owner instruction.
