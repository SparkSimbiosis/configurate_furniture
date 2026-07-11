# Slice 1 Implementation Plan

**Status:** Planning only. No implementation is authorized by this document.
**Authority:** [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md), [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md), [IMPLEMENTATION_DEPENDENCY_MAP](IMPLEMENTATION_DEPENDENCY_MAP.md), [DDD_CONTEXT_MAP](DDD_CONTEXT_MAP.md).
**Slice:** Website Adapter -> Canonical Submission -> Intake -> Lead Inbox -> Customer/Opportunity/FurnitureProject -> Timeline -> Next Action Task.

## 0. Repository inspection result

Actual repository state inspected before writing this plan:

- `rg --files` shows source research files and `docs/**` only.
- No application manifests were found: no `package.json`, lockfiles, `pyproject.toml`, `requirements*.txt`, `go.mod`, `Cargo.toml`, `.sln` or `.csproj`.
- No application source files were found: no `*.ts`, `*.tsx`, `*.js`, `*.jsx`, `*.py`, `*.go`, `*.rs`, `*.cs`, `*.java` or `*.php`.
- No routes/controllers/models/tests exist yet.
- Therefore every file/module below is a proposed future implementation target, not an existing code path.

This plan must be used as a pre-code implementation brief. A separate owner approval is still required before creating project scaffolding, dependency manifests, database schema/migrations or application code.

## 1. Slice 1 goal

Deliver the first operational backbone:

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

Business value: no legitimate request is lost, duplicated or silently disconnected from follow-up. A manager can receive an intake, qualify it, convert it into customer/project records, see the immutable business timeline and create the next action.

## 2. Planning assumptions

- One platform with explicit modules.
- Focused custom core.
- Modular monolith first.
- Owner + Manager roles only for Slice 1.
- Website integrates through an adapter and does not know internal CRM/Intake models.
- Business events are immutable.
- Current state is derived from event history through projections/materialized state.
- Full RBAC, customer accounts, configurator, pricing, quotes, documents, accounting, production and CNC are out of Slice 1.
- Physical stack, database product/version and auth/session mechanism are still owner approval checkpoints.

## 3. IMP item list

| ID | Item | Depends on | Blocks | Summary |
| --- | --- | --- | --- | --- |
| IMP-01 | Freeze Slice 1 contracts | owner approval checkpoint | all | Finalize canonical submission, event envelope, role assumptions and no-account boundary. |
| IMP-02 | Establish implementation skeleton | IMP-01 + stack approval | all code items | Create project scaffold only after separate owner go. |
| IMP-03 | Website Adapter contract | IMP-01 | IMP-04 | Accept website payload and translate to canonical submission. |
| IMP-04 | Intake acceptance and idempotency | IMP-03 | IMP-05, IMP-07 | Validate canonical submission, idempotency and immutable intake events. |
| IMP-05 | Lead Inbox read model | IMP-04 | IMP-06 | Project accepted intake into manager-visible lead list/detail. |
| IMP-06 | Lead qualification workflow | IMP-05 | IMP-07 | Assign, qualify/disqualify leads and emit events. |
| IMP-07 | Conversion transaction boundary | IMP-04, IMP-06 | IMP-08, IMP-09 | Convert qualified lead to Customer, Opportunity and FurnitureProject. |
| IMP-08 | Timeline projection | IMP-04, IMP-06, IMP-07 | UX acceptance | Show immutable business event history. |
| IMP-09 | Next Action Task | IMP-07 | Slice completion | Create and complete/cancel follow-up tasks. |
| IMP-10 | Slice 1 acceptance suite | IMP-03...IMP-09 | release readiness | Verify contracts, idempotency, auth, events, projections and conversion. |

## 4. Dependencies / DAG

```mermaid
flowchart TD
    IMP01["IMP-01 Freeze contracts"] --> IMP02["IMP-02 Implementation skeleton"]
    IMP01 --> IMP03["IMP-03 Website Adapter contract"]
    IMP03 --> IMP04["IMP-04 Intake acceptance + idempotency"]
    IMP04 --> IMP05["IMP-05 Lead Inbox read model"]
    IMP05 --> IMP06["IMP-06 Lead qualification workflow"]
    IMP04 --> IMP07["IMP-07 Conversion boundary"]
    IMP06 --> IMP07
    IMP04 --> IMP08["IMP-08 Timeline projection"]
    IMP06 --> IMP08
    IMP07 --> IMP08
    IMP07 --> IMP09["IMP-09 Next Action Task"]
    IMP03 --> IMP10["IMP-10 Acceptance suite"]
    IMP04 --> IMP10
    IMP05 --> IMP10
    IMP06 --> IMP10
    IMP07 --> IMP10
    IMP08 --> IMP10
    IMP09 --> IMP10
```

Critical path:

```text
IMP-01 -> IMP-03 -> IMP-04 -> IMP-05 -> IMP-06 -> IMP-07 -> IMP-08/IMP-09 -> IMP-10
```

`IMP-02` is intentionally blocked until the owner authorizes implementation and a stack/runtime decision.

## 5. Proposed affected modules

Because there is no current application code, these are logical modules for the future modular monolith. File paths must be chosen only after stack approval.

| Module | Slice 1 status | Responsibility | Must not own |
| --- | --- | --- | --- |
| `website-adapter` | In scope | Translate external website payload to canonical submission. | Internal CRM persistence. |
| `intake` | In scope | Canonical submission acceptance, idempotency, duplicate signals, intake events. | Lead workflow after creation. |
| `crm-leads` | In scope | Lead inbox, lead detail, assignment, qualification/disqualification. | Customer/project master data internals. |
| `customers` | In scope | Customer/contact create-or-link during conversion. | Lead lifecycle. |
| `opportunities` | In scope | Initial opportunity shell after conversion. | Project execution status. |
| `furniture-projects` | In scope | Initial project shell after conversion. | Configurator/pricing/production. |
| `timeline` | In scope | Immutable business event projection. | Arbitrary technical logs. |
| `tasks` | In scope | Next action task creation and completion/cancellation. | Source business transition authority. |
| `identity-access` | Minimal in scope | Owner + Manager identity/authorization boundary. | Full RBAC/customer accounts. |

## 6. Proposed future file areas

Not existing today. These are examples of areas to create after implementation authorization and stack selection:

| Area | Purpose |
| --- | --- |
| application entry/scaffold | runtime/bootstrap for the modular monolith |
| modules/website-adapter | public adapter boundary |
| modules/intake | canonical submission and idempotency |
| modules/crm-leads | inbox and lead workflow |
| modules/customers | customer/contact master |
| modules/opportunities | opportunity shell |
| modules/furniture-projects | project shell |
| modules/timeline | event history/projections |
| modules/tasks | next action |
| modules/identity-access | Owner + Manager authorization |
| tests/contracts | payload/event contract tests |
| tests/integration | idempotency/conversion/projection tests |

Do not create these files in this planning task.

## 7. Proposed data model

Logical entities only; not database tables/migrations.

### WebsiteSubmission

- `submissionId`
- `source`
- `receivedAt`
- `idempotencyKey`
- `requestHash`
- `rawPayloadRef`
- `adapterVersion`
- `status`: `received`, `replayed`, `rejected`, `accepted`

### CanonicalSubmission

- `canonicalSubmissionId`
- `websiteSubmissionId`
- `schemaVersion`
- `contact`
- `customerIntent`
- `sourceMetadata`
- `consent`
- `preferredContact`
- `normalizedAt`
- `validationResult`

### LeadIntake

- `leadIntakeId`
- `canonicalSubmissionId`
- `decision`: `accepted`, `rejected`, `duplicate_candidate`
- `reason`
- `leadId`
- `createdAt`

### Lead

- `leadId`
- `sourceRef`
- `status`: `new`, `assigned`, `contacting`, `qualified`, `disqualified`, `converted`
- `ownerUserId`
- `contactSummary`
- `qualification`
- `nextActionTaskId`

### Customer / Contact

- `customerId`
- `contactId`
- `displayName`
- `phones`
- `emails`
- `addressSummary`
- `createdFromLeadId`

### Opportunity

- `opportunityId`
- `customerId`
- `leadId`
- `status`: `discovery`
- `intentSummary`

### FurnitureProject

- `furnitureProjectId`
- `customerId`
- `opportunityId`
- `status`: `draft`
- `projectType`: optional/free text for Slice 1

### BusinessEvent / TimelineEvent

- `eventId`
- `eventType`
- `aggregateType`
- `aggregateId`
- `actorId` or `serviceId`
- `occurredAt`
- `correlationId`
- `causationId`
- `payloadRef` or safe payload
- `schemaVersion`

### Task

- `taskId`
- `projectId` or `leadId`
- `ownerUserId`
- `status`: `open`, `done`, `cancelled`
- `title`
- `dueAt`
- `createdFromEventId`

### User

- `userId`
- `role`: `owner`, `manager`
- `displayName`
- `status`: `active`, `disabled`

## 8. Proposed API contracts

Contract names only; not implementation endpoints until stack approval.

### Website Adapter

```text
POST /website-adapter/submissions
```

Input:

- website payload;
- idempotency key or adapter-generated key;
- source metadata;
- consent fields.

Output:

- receipt ID;
- status: `accepted`, `replayed`, `rejected`;
- safe message;
- correlation ID.

### Intake

```text
POST /intake/lead-submissions
```

Input:

- `CanonicalSubmission`;
- request hash;
- adapter version.

Output:

- `LeadIntake` decision;
- `Lead` reference if accepted;
- immutable event references.

### Lead Inbox

```text
GET /crm/leads
GET /crm/leads/{leadId}
POST /crm/leads/{leadId}/assign
POST /crm/leads/{leadId}/qualify
POST /crm/leads/{leadId}/disqualify
```

### Conversion

```text
POST /crm/leads/{leadId}/convert
```

Output:

- `customerId`;
- `opportunityId`;
- `furnitureProjectId`;
- `timelineEventIds`;
- optional first `taskId`.

### Timeline and Tasks

```text
GET /timeline?entityType=&entityId=
POST /tasks
POST /tasks/{taskId}/complete
POST /tasks/{taskId}/cancel
```

## 9. IMP DoD and tests/checks

### IMP-01 — Freeze Slice 1 contracts

DoD:

- website adapter input shape named;
- canonical submission required/optional fields named;
- event envelope named;
- idempotency behavior named;
- Owner + Manager role assumptions named.

Tests/checks:

- contract review checklist;
- no DB/code/deps created;
- owner approval captured for remaining open questions.

### IMP-02 — Establish implementation skeleton

DoD:

- stack/runtime selected by owner;
- repository scaffold plan approved;
- no extra modules beyond Slice 1.

Tests/checks:

- scaffold creates no business behavior before contracts;
- dependency list reviewed separately;
- no DB migration without explicit DB approval.

### IMP-03 — Website Adapter contract

DoD:

- accepts website payload through adapter boundary;
- does not expose internal models to website;
- produces `CanonicalSubmission`;
- returns safe receipt/rejection.

Tests/checks:

- valid payload -> canonical submission;
- malformed payload -> safe error;
- missing consent -> rejection;
- public response contains no internal IDs except allowed receipt/correlation.

### IMP-04 — Intake acceptance and idempotency

DoD:

- canonical submission validated;
- same idempotency key + same request replays original receipt;
- same key + different request rejected;
- accepted intake emits immutable events;
- lead creation is idempotent.

Tests/checks:

- idempotency happy replay;
- idempotency conflict;
- duplicate candidate does not destructive-merge;
- event append check;
- projection consistency check.

### IMP-05 — Lead Inbox read model

DoD:

- manager/owner can list and open leads;
- lead detail shows source summary and current state;
- read model is derived from events/projections;
- unauthorized access denied.

Tests/checks:

- list contains accepted lead;
- detail contains source summary and timeline;
- manager authorization;
- no raw sensitive payload leak.

### IMP-06 — Lead qualification workflow

DoD:

- lead can be assigned;
- lead can move through contacting/qualified/disqualified;
- disqualification requires reason;
- every transition emits immutable business event.

Tests/checks:

- allowed transitions pass;
- invalid transitions rejected;
- missing reason rejected;
- event sequence correct.

### IMP-07 — Conversion transaction boundary

DoD:

- qualified lead converts to Customer + Contact + Opportunity + FurnitureProject;
- conversion is repeat-safe;
- conversion emits events;
- converted lead is terminal.

Tests/checks:

- happy conversion;
- retry does not duplicate;
- rollback/failure leaves no partial current state;
- converted lead cannot be reconverted.

### IMP-08 — Timeline projection

DoD:

- timeline shows business events for lead/customer/project;
- timeline is projection from immutable event history;
- technical logs are excluded.

Tests/checks:

- event order stable;
- correlation ID visible internally;
- timeline updates after qualification/conversion/task events;
- sensitive payload not copied wholesale.

### IMP-09 — Next Action Task

DoD:

- project or lead can have next action task;
- task has owner/status/due date/title;
- task complete/cancel emits events;
- active lead/project has next action or explicit waiver.

Tests/checks:

- create task on conversion;
- complete task;
- cancel task with reason if required;
- permission check.

### IMP-10 — Slice 1 acceptance suite

DoD:

- all acceptance criteria pass;
- no out-of-scope module introduced;
- no customer account, pricing, quote, production or accounting behavior exists;
- documentation and implementation contracts match.

Tests/checks:

- end-to-end: website payload -> project -> timeline -> task;
- invalid payload;
- replay/conflict idempotency;
- authorization denial;
- conversion retry;
- event/projection reconciliation.

## 10. Recommended first code slice

After separate owner implementation approval, the first code slice should be:

```text
Website Adapter contract + Canonical Submission validation + Intake idempotency/events
```

Reason: it is the narrowest vertical foundation. It proves the adapter boundary and immutable event principle before building UI-heavy Lead Inbox behavior.

Do not start with the Lead Inbox UI before the canonical submission and event/idempotency contract are stable.

## 11. Risks

- No current application code exists, so scaffolding and stack choice are still required.
- Event-history-derived current state could be overbuilt if treated as full event sourcing immediately.
- Website integration shape is unknown.
- Canonical submission fields are not frozen.
- Auth/session mechanism is not selected.
- Database/schema work remains unauthorized.
- If Slice 1 expands into configurator/pricing, it will violate the accepted boundary.

## 12. Owner approval checkpoints

Before any code:

1. approve stack/runtime/scaffold approach;
2. approve exact website adapter shape;
3. approve canonical submission fields;
4. approve identity/session mechanism for Owner + Manager;
5. approve event-history implementation level;
6. approve whether DB/schema work is allowed and with what target.

Before any DB/migration:

- target database named;
- rollback/preflight plan named;
- migration scope reviewed separately.

Before any external service:

- provider named;
- cost/security/credentials policy approved.

## 13. Explicit out of scope

- application code in this planning task;
- database schema/migrations;
- dependency installation;
- deployment;
- merge/rebase/push;
- customer accounts;
- full RBAC;
- configurator implementation;
- pricing/estimate engine;
- quote/PDF generation;
- document storage implementation;
- official accounting;
- BOM/procurement/production/CNC;
- paid services;
- changes to ADR, canon, roadmap, backlog or Foundation Pack authority documents.
