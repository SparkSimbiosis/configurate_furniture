# Implementation Dependency Map

**Status:** Planning reference. No implementation is authorized by this document.
**Authority:** follows [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md) and [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md).

## Purpose

This map shows what must be decided or prepared before implementation can begin. It is intentionally not a task backlog and does not authorize code, database migrations or dependency installation.

## Critical path for Slice 1

```text
Accepted Owner Decisions
-> Architecture Baseline
-> Website Adapter Contract
-> Canonical Submission Contract
-> Event History / Projection Strategy
-> Owner + Manager Identity Direction
-> Slice 1 Implementation Plan
-> Code/DB work only after separate owner go
```

## Dependency table

| Dependency | Needed before | Current status | Blocking? | Notes |
| --- | --- | --- | --- | --- |
| Owner decisions | Architecture baseline | Accepted | No | Captured in `OWNER_DECISIONS_ACCEPTED.md`. |
| Architecture baseline | Implementation planning | Created | No | This package completes it. |
| Website adapter shape | Slice 1 contract freeze | Open | Yes | Need existing-site integration mode. |
| Canonical submission fields | Slice 1 contract freeze | Open | Yes | Must define required contact, source, consent and intent fields. |
| Event history/projection strategy | Data model planning | Open | Yes | Need choose append-only event log + projections vs fuller event sourcing. |
| Owner + Manager identity source | Auth planning | Open | Yes | Mechanism not chosen; roles accepted. |
| Spam/rate-limit approach | Public intake planning | Open | Yes | Can remain provider-neutral. |
| Development/runtime stack | Implementation planning | Open | Yes later | Not needed for architecture baseline, needed before code. |
| Persistence physical setup | DB work | Open | Yes later | No DB commands/migrations authorized. |
| Configurator fixture | Slice 2 | Partially accepted | No for Slice 1 | Wardrobes/custom cabinets accepted; details later. |
| Pricing policy | Slice 2 | Approximate only | No for Slice 1 | Avoid money logic in Slice 1 if possible. |
| File storage provider | Document work | Deferred | No for Slice 1 | Abstract interface accepted. |
| Accounting target | Accounting integration | Deferred | No | Out of core. |
| Production/CNC rules | Production slice | Deferred | No | Not Now. |

## Module dependency order

```text
Website Adapter
    depends on Canonical Submission contract

Intake
    depends on Website Adapter contract
    depends on idempotency rules
    emits immutable business events

CRM
    depends on Lead Intake acceptance
    owns lead inbox and conversion workflow

Customers / Opportunity / Furniture Projects
    depend on CRM conversion
    create initial project shell

Timeline
    depends on immutable business events
    provides projected business history

Tasks
    depends on CRM/project context
    owns next action
```

## Slice 1 dependency gates

Gate A — Contract gate:

- website adapter input shape named;
- canonical submission fields named;
- idempotency key/request hash behavior named.

Gate B — Event/state gate:

- immutable event envelope named;
- projection/current-state rule named;
- event retention/audit expectations named.

Gate C — Access gate:

- Owner + Manager identity mechanism chosen;
- minimum permissions named;
- customer account explicitly excluded.

Gate D — Implementation authorization gate:

- owner explicitly authorizes code;
- owner explicitly authorizes DB/schema work if needed;
- branch/worktree and commit plan named.

## Recommended implementation-plan sequence after owner go

1. Freeze Slice 1 contracts.
2. Draft event envelope and projection model.
3. Draft minimal data model without running migrations.
4. Choose runtime/framework only after implementation authorization.
5. Implement public adapter/intake path.
6. Implement Lead Inbox/conversion/project shell.
7. Implement Timeline/Tasks.
8. Validate acceptance criteria.

## Out of scope for Slice 1

- Configurator;
- Pricing;
- Quotes;
- Documents beyond optional receipt metadata;
- Production;
- Accounting;
- customer account;
- full RBAC;
- paid service integrations.
