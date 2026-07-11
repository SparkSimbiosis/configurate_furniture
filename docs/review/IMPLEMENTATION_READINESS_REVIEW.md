# Implementation Readiness Review

**Status:** Review only. No code, database work, dependency installation or commit authorized by this document.
**Date:** 2026-07-07
**Verdict:** `READY_WITH_DECISIONS`
**Scaffold planning readiness:** `READY`
**Code implementation readiness:** `READY_AFTER_SEPARATE_IMPLEMENTATION_GO`

## Reviewed authority

- [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md)
- [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md)
- [IMPLEMENTATION_DEPENDENCY_MAP](IMPLEMENTATION_DEPENDENCY_MAP.md)
- [DDD_CONTEXT_MAP](DDD_CONTEXT_MAP.md)
- [SLICE_1_IMPLEMENTATION_PLAN](SLICE_1_IMPLEMENTATION_PLAN.md)
- [OWNER_TECH_DECISIONS](OWNER_TECH_DECISIONS.md)

## Executive summary

The Slice 1 implementation plan is architecturally aligned with accepted owner decisions and with the current DDD context map.

Owner decisions B-01 through B-07 have now been recorded in [OWNER_TECH_DECISIONS](OWNER_TECH_DECISIONS.md). Scaffold planning can start. Actual scaffold/code/dependency work still requires separate implementation approval, and database schema/migrations remain blocked until a separate explicit DB go is given.

Recommended first implementation step remains:

```text
Website Adapter contract
-> Canonical Submission validation
-> Intake idempotency
-> immutable business event emission
```

This is still the narrowest useful vertical slice. It proves the public anti-corruption boundary, the canonical submission language, idempotency behavior and the immutable business event principle before Lead Inbox UI/workflow expansion.

## Review answers

### 1. Match with accepted owner decisions

Result: `PASS`

The implementation plan matches the accepted owner decisions:

- one platform with explicit modules;
- focused custom core, not generic ERP;
- modular monolith first;
- hybrid logical persistence;
- versioned/immutable business artifacts;
- public website integration through an adapter;
- preserved `Intake` concept;
- `Owner + Manager` only for MVP authentication;
- no customer account in MVP;
- accounting, production/CNC, configurator depth, pricing and quotes outside Slice 1.

No accepted owner decision is contradicted by the plan.

### 2. Conflicts between baseline, DDD map and implementation plan

Result: `PASS_WITH_NOTES`

No material conflict was found.

Notes:

- The DDD context map shows `CRM -> Timeline`, `CRM -> Tasks` and `CRM -> Customers` as related branches, while the implementation plan uses a stepwise sequence through lead qualification and conversion before Timeline/Task completion. This is an implementation ordering choice, not a domain conflict.
- The implementation plan correctly keeps Configurator, Pricing, Quotes, Production and Accounting out of Slice 1.
- The implementation plan correctly treats future file areas as proposed because repository inspection found no existing application scaffold.
- The plan should continue treating `OWNER_DECISIONS_ACCEPTED.md` and `ARCHITECTURE_BASELINE.md` as authoritative, while `OWNER_DECISION_PACK.md`, `DECISION_MATRIX.md`, `IMPLEMENTATION_DEPENDENCY_MAP.md`, `DDD_CONTEXT_MAP.md` and this review remain planning/reference artifacts.

### 3. IMP dependency validity and acyclicity

Result: `PASS_WITH_GATING_NOTE`

The IMP dependency graph is acyclic.

Main path:

```text
IMP-01
-> IMP-03
-> IMP-04
-> IMP-05
-> IMP-06
-> IMP-07
-> IMP-08 / IMP-09
-> IMP-10
```

Important gating note:

- `IMP-02 Establish implementation skeleton` is a global implementation gate. The plan states that it is blocked until stack/runtime and scaffold approval.
- Before any actual code, implementers should treat `IMP-02` as a required precondition for `IMP-03` through `IMP-10`, even though the Mermaid graph presents it as a separate branch from `IMP-01`.

This does not block the plan, but it must be respected before scaffold/code work begins.

### 4. DoD and tests realism

Result: `PASS`

The DoD and tests are realistic for a first modular-monolith slice:

- contract tests for website payload to canonical submission;
- validation tests for required/optional fields;
- idempotency replay/conflict checks;
- immutable event append checks;
- projection checks for Lead Inbox and Timeline;
- workflow tests for lead qualification and conversion;
- permission checks for `Owner + Manager`;
- no customer account tests;
- no Configurator/Pricing/Quotes/Production/Accounting tests in Slice 1.

Caution:

- Some tests depend on the exact scaffold defaults and selected test runner.
- TypeScript + Node.js backend is approved for planning, but executable commands remain unavailable until scaffold/dependency work is separately authorized.

### 5. Owner decisions that block the first code slice

Owner decisions B-01 through B-07 have been recorded. Their current readiness status:

| ID | Current status | Readiness impact |
| --- | --- | --- |
| `B-01` | Partially resolved | TypeScript + Node.js modular monolith approved. Exact scaffold/package/test-runner selection remains a scaffold-planning output. |
| `B-02` | Resolved for first contract slice | HTTP POST JSON lead-form endpoint approved. Website remains isolated from internal CRM models. |
| `B-03` | Resolved | Required and optional `CanonicalSubmission` fields are frozen for Slice 1 validation. |
| `B-04` | Resolved | Idempotency key, request hash, replay, conflict and duplicate-candidate behavior are defined. |
| `B-05` | Resolved | Append-only business event log + projections approved. Full event sourcing is explicitly not part of Slice 1. |
| `B-06` | Resolved for planning | Owner + Manager with simple seeded users / dev auth allowed. Exact mechanics can follow scaffold defaults. |
| `B-07` | Partially resolved | Scaffold planning and lightweight local persistence if needed are allowed. DB/schema/migrations remain separately blocked. |

Blocking before DB/migrations specifically:

| ID | Decision needed | Why it blocks |
| --- | --- | --- |
| `DB-01` | Named database target | No schema/migration work may start without explicit target approval. |
| `DB-02` | Migration command/tool authorization | DB verification and migrations are explicitly gated by owner policy. |
| `DB-03` | Initial event/projection storage shape | Needed if implementation persists immutable events and current-state projections. |

### 6. Recommended first code slice

Result: `CONFIRMED`

Keep the first code slice as:

```text
Website Adapter contract
-> Canonical Submission validation
-> Intake acceptance/idempotency
-> immutable event emission
```

Do not start with:

- Lead Inbox UI;
- Customer/Opportunity/FurnitureProject conversion;
- Timeline UI;
- Task UI;
- Configurator/Pricing/Quotes;
- database migrations without explicit owner approval.

Reason:

The adapter/intake path is the source of the Slice 1 lifecycle. If this contract is unstable, every downstream module will inherit churn.

### 7. Minimum decisions required before scaffold/code

Minimum decisions now sufficient for scaffold planning:

1. TypeScript + Node.js backend, modular monolith.
2. HTTP POST JSON Website Adapter boundary.
3. Frozen Slice 1 `CanonicalSubmission` required/optional fields.
4. Idempotency behavior and duplicate-candidate handling.
5. Append-only business event log + projections, not full event sourcing.
6. Owner + Manager with simple seeded users / dev auth acceptable for Slice 1.
7. Scaffold planning first; lightweight local persistence may be proposed if needed.

Still required before actual scaffold/code/dependency work:

1. Separate owner go for implementation work.
2. Exact scaffold/module/package layout.
3. Concrete test runner from scaffold defaults.
4. Confirmation whether first implementation uses no persistence, file/local persistence or another lightweight local option.
5. If persistence crosses into DB/schema/migrations, separate DB go with named target and verification scope.

## Readiness finding list

| ID | Severity | Finding | Blocking | Recommendation |
| --- | --- | --- | --- | --- |
| `RR-01` | HIGH | No application scaffold exists today. | Yes, for code; no, for scaffold planning. | Use B-01 to prepare a concrete TypeScript + Node.js modular-monolith scaffold plan. |
| `RR-02` | HIGH | Website Adapter and `CanonicalSubmission` contracts were not frozen. | Resolved for planning. | Use B-02 and B-03 as the first contract authority. |
| `RR-03` | HIGH | Idempotency and duplicate handling were not fully decided. | Resolved for planning. | Use B-04 for replay, conflict and duplicate-candidate behavior. |
| `RR-04` | HIGH | Event-history depth was intentionally open. | Resolved for planning. | Use B-05: append-only business event log + projections; no full event sourcing. |
| `RR-05` | MEDIUM | `IMP-02` is a global code gate but visually separate in the DAG. | No, if respected. | Treat `IMP-02` as prerequisite for all code IMPs during implementation. |
| `RR-06` | MEDIUM | Tests are realistic but not executable until stack/test runner exists. | No. | Convert checks to concrete test commands after scaffold approval. |
| `RR-07` | LOW | Authority hierarchy should stay explicit during implementation. | No. | Keep accepted decisions and architecture baseline authoritative; treat matrix/review docs as reference. |
| `RR-08` | HIGH | DB/schema/migrations remain explicitly unauthorized. | Yes, for DB work only. | Use local/no-DB planning unless owner gives separate DB target and scope. |

## Out of scope confirmed

Still out of scope for Slice 1 implementation:

- production/CNC;
- Configurator depth beyond named future boundary;
- Pricing and Quotes;
- accounting integrations;
- customer accounts;
- full RBAC;
- external paid services;
- deployment;
- merge/push/rebase;
- database migrations without explicit owner approval;
- ADR/canon/roadmap changes unless separately authorized.

## Verdict

`READY_WITH_DECISIONS`

The plan is coherent and implementable. Owner decisions B-01 through B-07 are now recorded, so scaffold planning can start. First code/dependency work still requires a separate implementation go. Database schema/migrations remain blocked until separate explicit DB approval.

Recommended next owner action:

```text
Prepare a concrete TypeScript + Node.js modular-monolith scaffold plan for Slice 1:
module layout,
package/test-runner choice from scaffold defaults,
HTTP POST JSON Website Adapter contract,
CanonicalSubmission validation,
idempotency/request-hash rules,
append-only business event log + projections,
Owner + Manager dev auth,
and no-DB/lightweight-local persistence boundary.
```
