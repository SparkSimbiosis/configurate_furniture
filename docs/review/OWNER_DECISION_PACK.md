# Owner Decision Pack

**Status:** Reference rationale. Owner decisions are captured in [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md); planning authority is consolidated in [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md).
**Scope:** owner decisions needed to disposition ADR-001...ADR-010 and prepare Slice 1.
**Verifier note:** Foundation verifier report is partial (`INCOMPLETE / NOT VERIFIED`); use this pack as a decision aid, not as fully independent verification.

## Executive recommendation

Approve the smallest reversible direction for the next step:

1. build a focused custom core for the furniture workflow;
2. keep it as a modular monolith first;
3. use relational workflow state plus schema-validated configuration versions;
4. keep customer configuration separate from engineering/production truth;
5. start Slice 1 with public intake -> lead -> project -> timeline/task, before configurator/pricing.

This does not approve application code, database migrations, final stack, auth/session mechanism, paid services, accounting integration, production/CNC scope or customer accounts.

## ADR consistency review

| ADR | Review status | Consistency finding | Evidence strength | Slice 1 impact |
| --- | --- | --- | --- | --- |
| ADR-001 Product boundaries/foundation | OWNER DECISION REQUIRED NOW | Consistent with architecture/options. | Medium/high. | Blocks product shape. |
| ADR-002 Modular monolith | OWNER DECISION REQUIRED NOW | Consistent with module map and MVP transactions. | High. | Blocks implementation architecture. |
| ADR-003 Persistence strategy | OWNER DECISION REQUIRED NOW | Consistent after PostgreSQL wording fix; DB product/version still not accepted. | High for logical model. | Blocks data-contract planning. |
| ADR-004 Configuration vs engineering | SAFE DEFAULT AVAILABLE | Consistent with source-of-truth and MVP Not Now. | High. | Does not block Slice 1 if configurator deferred. |
| ADR-005 Versioning/immutability | SAFE DEFAULT AVAILABLE | Consistent with source-of-truth/status/versioning. | High. | Needed conceptually for audit, but config/quote versions can wait for Slice 2. |
| ADR-006 Estimate/quote/order | CAN BE DEFERRED | Consistent with versioning and commercial truth hierarchy. | Medium/high. | Slice 2 blocker, not Slice 1. |
| ADR-007 MVP boundary | OWNER DECISION REQUIRED NOW | Consistent with MVP scope. | Medium/high. | Blocks first slice selection. |
| ADR-008 File storage | CAN BE DEFERRED | Consistent with data spec; provider not chosen. | High for boundary, low for provider. | Not blocking unless file upload enters Slice 1. |
| ADR-009 Accounting boundary | SAFE DEFAULT AVAILABLE | Consistent with Not Now and operational finance distinction. | Medium/high. | Safe default: no accounting in Slice 1. |
| ADR-010 Auth/permissions | OWNER DECISION REQUIRED NOW | Consistent with security baseline; mechanism intentionally deferred. | High for need, low for mechanism. | Blocks who can access Lead Inbox/convert leads. |

No direct conflict was found between ADR-001...ADR-010. The prompt references older ADR filenames, but the actual repository ADR set is the one listed in `docs/adr/README.md`.

## Decision D-01 — Product boundaries

### Why this must be decided

The owner must confirm whether Public Website, CRM/Operations, Furniture Configurator and Engineering Core are parts of one platform or separate systems. This determines contracts, navigation, ownership and future extraction path.

### What is known

Foundation Pack separates website intake, CRM operations, configurator, future engineering core and external accounting. Evidence supports separation of lifecycles and source-of-truth boundaries.

### Option A — One platform with explicit modules

Pros:
- simplest user experience and audit trail;
- easiest Slice 1 path;
- future configurator/BOM can attach through internal contracts.

Cons:
- custom core must implement some CRM basics.

Consequences:
- module boundaries matter from day one, but deployment can stay simple.

### Option B — Separate products integrated later

Pros:
- could isolate public website or configurator work.

Cons:
- more integration work before value is proven;
- harder to keep version provenance coherent.

Consequences:
- public intake and CRM conversion become integration projects.

### Recommendation

Choose Option A: one platform with explicit modules and adapter boundaries.

### Why

It validates the business workflow fastest and keeps a path to future engineering/BOM without prematurely creating separate products.

### Revisit Trigger

Revisit if a current production website or ERP already owns critical workflow that cannot be replaced or wrapped.

### Blocks Slice 1

YES.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-02 — Foundation strategy

### Why this must be decided

The team needs to know whether to build a focused core, fork a CRM, start from ERP, or use hybrid integration.

### What is known

No verified third-party CRM/ERP is proven as a furniture configurator/engineering foundation. Existing candidates are useful references only.

### Option A — Focused custom core

Pros:
- best fit for configurator/versioning/source-of-truth rules;
- full UX control;
- avoids deep fork debt.

Cons:
- must implement CRM basics;
- schedule depends on disciplined slice scope.

Consequences:
- product design remains domain-specific.

### Option B — CRM fork

Pros:
- starts with lead/customer primitives.

Cons:
- does not solve deterministic configurator or engineering boundaries;
- license/customization risk.

Consequences:
- product may inherit a generic CRM mental model.

### Option C — ERP-first

Pros:
- stronger future BOM/procurement/accounting coverage.

Cons:
- too broad for Slice 1;
- customization and UX cost likely high.

Consequences:
- early work shifts from customer workflow validation to ERP adaptation.

### Recommendation

Choose Option A, with ERP/CRM products kept as references or future integrations.

### Why

The project needs a custom configurator and auditable version chain more than a generic CRM/ERP shell.

### Revisit Trigger

Revisit if production/MRP becomes the first business-critical milestone.

### Blocks Slice 1

YES.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-03 — Architecture style

### Why this must be decided

Slice 1 needs transactional consistency between submission, lead, conversion, project, task and audit.

### What is known

No evidence supports independent service scaling or separate teams. The Foundation Pack recommends modular monolith first.

### Option A — Modular monolith first

Pros:
- simpler transactions;
- easier testing;
- clear future extraction path.

Cons:
- requires discipline around module boundaries.

Consequences:
- modules communicate through application services/contracts, not shared persistence internals.

### Option B — Microservices now

Pros:
- independent deployment later.

Cons:
- adds distributed failure before product value is proven.

Consequences:
- Slice 1 becomes infrastructure-heavy.

### Recommendation

Choose Option A.

### Why

It is the lowest-risk way to validate the workflow and preserve future extraction signals.

### Revisit Trigger

Revisit after evidence of separate scaling, ownership, release cadence or regulatory isolation.

### Blocks Slice 1

YES.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-04 — Persistence strategy

### Why this must be decided

Even before migrations, Slice 1 planning needs a logical data model: relational workflow state and versioned configuration documents are different things.

### What is known

Data spec supports validated JSON configuration and relational workflow metadata. Foundation Pack does not accept a hosted provider or database version.

### Option A — Hybrid logical model

Pros:
- relational integrity for workflow;
- JSON document contract for future configurator;
- matches evidence.

Cons:
- requires schema governance.

Consequences:
- Slice 1 can plan relational workflow records; Slice 2 can add configuration versions.

### Option B — Relational-only

Pros:
- simpler querying.

Cons:
- fights portable configuration JSON requirement.

Consequences:
- configurator becomes harder to evolve.

### Option C — JSON-heavy

Pros:
- fast early prototyping.

Cons:
- weak workflow, access and audit constraints.

Consequences:
- likely cleanup debt.

### Recommendation

Choose Option A: hybrid logical model. Do not choose managed hosting yet.

### Why

It preserves workflow integrity and future configuration provenance without premature infrastructure commitment.

### Revisit Trigger

Revisit only if a concrete platform constraint makes PostgreSQL/JSONB unavailable.

### Blocks Slice 1

YES.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-05 — Configurator source of truth

### Why this must be decided

The owner must confirm that customer configuration is not production engineering truth.

### What is known

Data spec separates input configuration, computed model and production outputs. MVP preview/pricing must be preliminary.

### Option A — Configuration snapshot as sales/customer truth

Pros:
- safe for MVP;
- keeps production validation separate.

Cons:
- cannot promise manufacturability in Slice 1/2.

Consequences:
- customer-visible wording must say preliminary/non-production.

### Option B — Production-ready configurator now

Pros:
- seems closer to manufacturing automation.

Cons:
- unsupported by evidence and fixtures.

Consequences:
- high risk of wrong dimensions/BOM/CNC assumptions.

### Recommendation

Choose Option A.

### Why

It allows future engineering/BOM extension without pretending the first configurator is manufacturing authority.

### Revisit Trigger

Revisit when a validated furniture fixture and engineering rule test suite exist.

### Blocks Slice 1

NO if Slice 1 excludes configurator; YES before Slice 2.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-06 — Versioning and snapshots

### Why this must be decided

The system must preserve what was submitted, frozen, sent or approved.

### What is known

Foundation Pack consistently separates drafts from immutable content versions.

### Option A — Draft -> submitted/frozen/sent immutable versions

Pros:
- strong auditability;
- supports quote and future BOM provenance.

Cons:
- more model discipline than mutable records.

Consequences:
- corrections create new versions, not hidden edits.

### Option B — Mutable records plus audit log

Pros:
- simpler first CRUD.

Cons:
- downstream references become ambiguous.

Consequences:
- quote/configuration history may be unreliable.

### Recommendation

Choose Option A as the default rule.

### Why

It is central to the whole platform and cheaper to establish early than retrofit.

### Revisit Trigger

Revisit only for drafts/temporary records, not issued artifacts.

### Blocks Slice 1

NO for full config/quote versioning, but YES for submission receipt idempotency/audit rules.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-07 — Estimate and quote immutability

### Why this must be decided

Slice 2 needs clear commercial artifact semantics; Slice 1 can defer implementation.

### What is known

Estimate is internal calculation evidence; Quote is customer-facing offer evidence. Order/contract commitment remains legally undefined.

### Option A — Mutable estimate draft, frozen estimate, immutable sent quote

Pros:
- clean audit trail;
- hides internal costs from customer artifacts.

Cons:
- requires explicit revision flow.

Consequences:
- changes create new versions.

### Option B — Mutable quote until order

Pros:
- operationally flexible.

Cons:
- risks changing what customer saw.

Consequences:
- weaker legal/commercial traceability.

### Recommendation

Choose Option A.

### Why

It matches source-of-truth and versioning rules and avoids future disputes.

### Revisit Trigger

Revisit after legal approval semantics are defined.

### Blocks Slice 1

NO. Blocks Slice 2.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-08 — File storage boundary

### Why this must be decided

Generated quotes and attachments need a boundary even if provider choice waits.

### What is known

The data spec says files stay outside JSON and are referenced by metadata/hash.

### Option A — Metadata in core, bytes behind storage abstraction

Pros:
- provider-neutral;
- compatible with local development and object storage later.

Cons:
- requires access policy and retention design.

Consequences:
- no paid provider decision now.

### Option B — Store files in database by default

Pros:
- fewer moving parts early.

Cons:
- conflicts with source boundary and can grow poorly.

Consequences:
- harder migration later.

### Recommendation

Choose Option A. Use local development storage later if implementation starts; do not pick paid production provider now.

### Revisit Trigger

Revisit when hosting, retention and malware scanning requirements are known.

### Blocks Slice 1

NO unless Slice 1 includes uploads. It does not need to.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-09 — Accounting boundary

### Why this must be decided

The platform must avoid accidentally becoming official accounting software.

### What is known

Operational payment facts and commercial documents are useful, but jurisdiction/tax/accounting system are unknown.

### Option A — No official accounting in core

Pros:
- avoids legal/tax scope;
- keeps MVP focused.

Cons:
- manual accounting remains external.

Consequences:
- future adapter consumes immutable commercial/payment facts.

### Option B — Build accounting-lite into MVP

Pros:
- could look complete to owner.

Cons:
- high legal and product risk.

Consequences:
- large scope expansion.

### Recommendation

Choose Option A.

### Why

It keeps statutory responsibility outside the custom core until explicit accounting decisions exist.

### Revisit Trigger

Revisit when jurisdiction, tax policy and target accounting system are supplied.

### Blocks Slice 1

NO. Safe default is no accounting.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Decision D-10 — Authentication and permissions

### Why this must be decided

Slice 1 includes an internal Lead Inbox and conversion actions. It needs at least a minimal user/role model.

### What is known

The final auth/session mechanism is not evidenced. Role/access and cost visibility are owner decisions.

### Option A — Owner + manager minimal internal roles

Pros:
- enough for assignment/conversion;
- avoids full RBAC complexity.

Cons:
- still needs session/auth implementation decision later.

Consequences:
- no customer account in Slice 1.

### Option B — One owner only

Pros:
- simplest permission model.

Cons:
- does not test assignment/manager workflow.

Consequences:
- lower operational learning.

### Option C — Full RBAC now

Pros:
- flexible.

Cons:
- premature policy surface.

Consequences:
- delays Slice 1.

### Recommendation

Choose Option A for Slice 1. Defer final auth/session mechanism, customer accounts and full RBAC.

### Why

It validates internal workflow without enterprise permission design.

### Revisit Trigger

Revisit when more staff roles, cost visibility rules or customer portal requirements are known.

### Blocks Slice 1

YES.

### Owner Response

[ ] Accept recommendation
[ ] Choose option: ___
[ ] Defer
[ ] Reject
Comment:

## Additional MVP decisions

### MVP furniture type

Recommendation: **generic rectangular carcass** for the first configurator fixture.

Why: it tests dimensions, material, shelves/fronts and future component/rule decomposition without kitchen-specific complexity. It is safer than production-ready cabinet logic and more useful than a purely abstract form.

Blocks Slice 1: NO if configurator is Slice 2; blocks Slice 2.

### Visualization depth

Recommendation: **2D + simple isometric preview** for Slice 2.

Why: enough for customer comprehension and future model mapping, less complex than full 3D.

Blocks Slice 1: NO.

### Preliminary pricing

Recommendation: **range or simple material + fixed coefficients**, explicitly marked preliminary.

Why: avoids false precision while still validating commercial workflow. Exact tax/rounding waits for owner input.

Blocks Slice 1: NO. Blocks Slice 2.

### Customer save flow

Recommendation: **submit configuration without customer account** in early MVP; later use secure link/magic link if owner wants return flow.

Why: avoids premature account/auth scope.

Blocks Slice 1: NO.

### Currency and jurisdiction

Recommendation: **one working currency, no tax logic, no official accounting**.

Why: enough for internal estimates and avoids multi-country accounting.

Blocks Slice 1: only if money appears in Slice 1; otherwise can wait for Slice 2.
