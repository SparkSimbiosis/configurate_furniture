# Owner Decisions Accepted

**Status:** Owner decisions captured from direct owner response.
**Date:** 2026-07-07
**Scope:** ADR disposition and Slice 1 freeze preparation.
**Commit status:** Not committed by this document.

## Accepted architecture decisions

| Decision | Owner decision | Implementation meaning |
| --- | --- | --- |
| D-01 Product boundaries | One platform with explicit modules. | Website, CRM, configurator, production, documents and pricing are modules of one platform, not separate products. |
| D-02 Foundation strategy | Focused custom core. | Build around furniture workflow; do not build a generic ERP. |
| D-03 Architecture style | Modular monolith first. | Use bounded contexts and internal contracts; service extraction remains a later option. |
| D-04 Persistence strategy | Hybrid logical persistence. | Relational workflow/operations plus immutable versioned snapshots for configurations, documents and accepted decisions. |
| D-05 Configurator source of truth | Versioned Configuration Model. | Configuration is the source of truth for the furniture item; production documents are derived artifacts. |
| D-06 Versioning and snapshots | Immutable snapshots. | Every significant version is fixed and not changed after approval. |
| D-07 Estimate and quote immutability | Approved artifacts are immutable. | Any change creates a new revision. |
| D-08 File storage boundary | Abstract storage interface. | MVP may use local storage; provider-specific adapters come later. |
| D-09 Accounting boundary | Out of core. | Accounting integrates later and is not part of the core. |
| D-10 Authentication | Owner + Manager. | Minimal internal roles for Slice 1; full RBAC later. |

## Accepted MVP decisions

| Topic | Owner decision | Notes |
| --- | --- | --- |
| Furniture type | Wardrobes / custom cabinets. | Use as the direction for the first configurator fixture after Slice 1. |
| Visualization | Simple previews only. | No production-grade CAD/3D promise. |
| Preliminary pricing | Approximate pricing only. | Must remain visibly approximate until estimate rules are approved. |
| Customer save flow | No customer account; manager saves the project. | Avoids customer-account scope in MVP. |
| Currency | Single jurisdiction. | No multi-country accounting. |

## Accepted Slice 1

Slice 1 is approved with the word and context **Intake** preserved:

```text
Website
-> Website Submission
-> Lead Intake
-> Lead Inbox
-> Customer
-> Opportunity
-> Furniture Project
-> Timeline
-> Tasks
```

## Accepted website integration boundary

The public website integrates through an adapter and does not know the internal model:

```text
Website
-> Website Adapter
-> Canonical Submission
-> Lead Intake
```

## New accepted architecture principle

```text
All business events are immutable.
Current state is always derived from event history.
Approved business artifacts are never modified in place.
```

Interpretation for planning: this principle requires an append-only business event history and materialized current state/projections. It does not by itself authorize implementation work, database migrations or a full event-sourcing infrastructure decision without the next planning gate.

## Still not authorized

- application code;
- database schema/migrations;
- dependency installation;
- deployment;
- merge/rebase/push;
- paid external services;
- production/CNC implementation;
- official accounting integration;
- full RBAC/customer accounts.
