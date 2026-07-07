# Slice 1 Proposal

**Status:** Reference proposal aligned with [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md). Not yet authorized for implementation.
**Approved first slice:** Website Adapter -> Lead Intake -> CRM/project/timeline/tasks.

## 1. User Value

The owner gets a reliable way to capture a public request, avoid duplicate/lost leads, assign a responsible person, convert a qualified lead into a customer/project, and see an audit timeline with the next action.

This slice proves the operational backbone before adding configurator, estimate, quote, document or production complexity.

## 2. Included

- public website adapter contract;
- canonical submission contract;
- idempotent submission receipt;
- Lead Intake;
- lead creation;
- manager/owner Lead Inbox;
- lead detail with source summary and activity timeline;
- lead qualification/disqualification;
- conversion to Customer + Opportunity + FurnitureProject;
- next action Task;
- basic audit events;
- minimal internal users/roles needed for the flow.

## 3. Explicitly Excluded

- configurator UI and configuration snapshots;
- estimate engine;
- quote/PDF generation;
- file uploads;
- customer accounts;
- payment tracking;
- official accounting;
- BOM, procurement, production, CNC;
- paid external services;
- final framework/auth/provider choices.

## 4. Roles

Recommended for Slice 1:

- Visitor/customer: submits a public request.
- Owner: can view and convert leads; can manage assignments.
- Manager: can view assigned leads, qualify/disqualify and create next actions.

Full RBAC, customer accounts and cost-visibility rules are deferred.

## 5. Workflow

```text
Website
-> Website Adapter
-> Canonical Submission
-> Lead Intake
-> Lead Inbox
-> Qualification / Disqualification
-> Customer
-> Opportunity
-> Furniture Project
-> Timeline
-> Tasks
```

## 6. Entities

Only necessary entities:

- `WebsiteSubmission`
- `CanonicalSubmission`
- `LeadIntake`
- `Lead`
- `LeadSource`
- `Customer`
- `Contact`
- `Opportunity`
- `FurnitureProject`
- `Task`
- `Activity`
- `AuditEvent`
- `User`

Do not introduce `Estimate`, `Quote`, `DocumentVersion`, `ConfiguratorVersion`, `BOM`, `Order` or `Payment` in Slice 1.

## 7. State Transitions

Lead states:

```text
new -> assigned -> contacting -> qualified -> converted
new/assigned/contacting -> disqualified
```

FurnitureProject:

```text
draft
```

Task:

```text
open -> done
open -> cancelled
```

Terminal states are not reopened. Re-engagement creates a new lead linked to history.

## 8. API Boundaries

Contract proposals only, not implementation details:

- `POST /website-adapter/submissions` — adapter boundary, idempotent, versioned payload.
- `CanonicalSubmission` — internal contract emitted by the adapter, not known by the website.
- `POST /intake/lead-submissions` — internal intake boundary.
- `GET /crm/leads` — authenticated Lead Inbox.
- `GET /crm/leads/{id}` — authenticated lead detail.
- `POST /crm/leads/{id}/assign`
- `POST /crm/leads/{id}/qualify`
- `POST /crm/leads/{id}/disqualify`
- `POST /crm/leads/{id}/convert` — transactional conversion.
- `POST /crm/leads/{id}/tasks`

## 9. UI Surfaces

- public submission form;
- submission receipt/safe duplicate response;
- Lead Inbox;
- lead detail page;
- conversion review dialog;
- customer/project landing page;
- activity timeline and next action panel.

## 10. Audit Events

- `submission.received`
- `canonical_submission.created`
- `lead_intake.accepted`
- `lead_intake.rejected`
- `submission.replayed`
- `submission.rejected`
- `lead.created`
- `lead.assigned`
- `lead.status_changed`
- `lead.disqualified`
- `lead.converted`
- `customer.created_or_linked`
- `project.created`
- `task.created`
- `task.completed`

Every business event is immutable and should include actor/service, time, correlation ID and relevant entity IDs. Sensitive payload should be referenced, not copied wholesale. Current state is a materialized view/projection derived from event history.

## 11. Security Baseline

- server-side validation for public submission;
- payload size and content-type limits;
- idempotency key plus request hash;
- spam/bot mitigation hook without choosing a paid provider;
- authenticated access for internal CRM screens;
- authorization check for conversion;
- no customer account in Slice 1;
- no internal cost/margin data in Slice 1;
- no secrets in logs/events.

Final auth/session mechanism remains owner decision.

Owner decisions already accepted for Slice 1:

- roles: Owner + Manager;
- customer account: excluded;
- website integration: adapter boundary;
- internal model: hidden from public website.

## 12. Acceptance Criteria

- same idempotency key + same request returns original receipt;
- website payload is converted to canonical submission by adapter;
- public website cannot write internal CRM/Intake records directly;
- same idempotency key + different request is rejected;
- one accepted submission creates at most one lead;
- manager can qualify or disqualify with reason;
- conversion creates linked Customer, Opportunity and FurnitureProject atomically;
- retrying conversion does not duplicate project path;
- active lead has owner and next action or explicit waiver;
- unauthorized user cannot read/convert lead;
- timeline shows actor, time, correlation and transition.

## 13. Test Scenarios

- valid public submission happy path;
- invalid payload rejected safely;
- duplicate retry returns original receipt;
- idempotency conflict rejected;
- spam/oversized input rejected;
- lead assignment and qualification;
- disqualification with reason;
- conversion rollback on simulated failure;
- unauthorized access denied;
- audit timeline contains required immutable business events.

## 14. Deferred Decisions

Can wait until Slice 2:

- wardrobes/custom cabinets fixture details;
- configurator depth;
- visualization depth;
- preliminary pricing formula;
- quote/order semantics;
- file storage provider;
- tax/currency details unless money enters Slice 1;
- customer save/magic-link/account flow.

Can wait beyond MVP:

- production/CNC;
- official accounting integration;
- ERP/MRP;
- full RBAC;
- paid external providers.

## 15. Blocking Owner Decisions

Needed before implementation planning:

1. Exact existing website adapter shape: embedded form, endpoint, static-site form handler or server-side adapter.
2. Minimal fields for canonical submission.
3. Owner/manager identity source for implementation planning.
4. Whether event-history-derived current state is implemented in Slice 1 as full event sourcing or as append-only business event log plus materialized projections.

## Slice comparison

| Candidate | Pros | Cons | Recommendation |
| --- | --- | --- | --- |
| Website Adapter -> Lead Intake -> CRM/project | proves operational backbone, keeps website decoupled, preserves Intake pattern | does not test configurator yet | Approved first |
| Simple configurator -> snapshot -> lead/project | tests differentiating product earlier | requires furniture fixture, validation, pricing/preview decisions | Choose second |

## Recommendation

Start with Website Adapter -> Canonical Submission -> Lead Intake -> CRM/project/timeline/tasks. It is the smallest end-to-end slice that produces business value, preserves the Intake pattern and creates the backbone needed by the configurator slice.
