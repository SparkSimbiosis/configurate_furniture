# Owner Tech Decisions for Slice 1

**Status:** Owner-approved implementation-readiness decisions.
**Date:** 2026-07-07
**Scope:** Slice 1 planning and scaffold readiness.
**Authority:** Supplements [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md), [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md), [IMPLEMENTATION_DEPENDENCY_MAP](IMPLEMENTATION_DEPENDENCY_MAP.md), [DDD_CONTEXT_MAP](DDD_CONTEXT_MAP.md) and [SLICE_1_IMPLEMENTATION_PLAN](SLICE_1_IMPLEMENTATION_PLAN.md).

This document records owner decisions B-01 through B-07 for Slice 1 implementation readiness.

It does not authorize application code, dependency installation, database schema/migrations, deployment, merge, push or rebase.

## B-01 Stack/runtime

**Decision:** Use TypeScript + Node.js backend, modular monolith.

**Implementation meaning:**

- Backend implementation should be TypeScript on Node.js.
- The architecture remains modular monolith first.
- Module boundaries should follow the accepted DDD context map.
- Test runner is TBD by scaffold defaults.

**Status:** Resolved for scaffold planning. Partially open for exact scaffold/package/test-runner selection.

## B-02 Website Adapter

**Decision:** Start with HTTP POST JSON endpoint.

**Implementation meaning:**

- External website sends a simple lead form payload.
- The public website must not know internal CRM models.
- Website Adapter remains the anti-corruption layer between website payloads and platform canonical submission language.

**Status:** Resolved for first contract slice. Detailed request/response examples may be finalized during scaffold planning.

## B-03 CanonicalSubmission fields

**Decision:** Freeze minimum `CanonicalSubmission` fields for Slice 1.

Required fields:

- `name`
- `phone_or_email`
- `message`
- `source`
- `consent`
- `received_at`

Optional fields:

- `furniture_type`
- `room`
- `approximate_dimensions`
- `budget_hint`
- `preferred_contact`
- `attachments`
- `utm`
- `page_url`

**Status:** Resolved for first validation contract.

## B-04 Idempotency

**Decision:** Use explicit `idempotency_key` if provided. Otherwise generate `request_hash` from normalized payload, source and received date bucket.

Rules:

- Same key + same hash = replay.
- Same key + different hash = conflict.
- Potential duplicate by phone/email = `duplicate_candidate`, not auto-merge.

**Status:** Resolved for intake contract.

## B-05 Event history

**Decision:** Use append-only business event log + projections.

**Implementation meaning:**

- Business events are immutable.
- Current state is derived from event history through projections/materialized state.
- Do not implement full event sourcing yet.

**Status:** Resolved for Slice 1 level of event-history implementation.

## B-06 Auth/session

**Decision:** Slice 1 supports Owner + Manager.

**Implementation meaning:**

- Implementation may start with simple seeded users / dev auth.
- No customer accounts.
- Full RBAC later.

**Status:** Resolved for Slice 1 planning. Exact dev-auth mechanics can be selected with scaffold defaults.

## B-07 Persistence

**Decision:** Allow scaffold planning first. For first implementation choose lightweight local persistence if needed, but database schema/migrations require separate explicit go.

**Implementation meaning:**

- No production DB yet.
- No database schema or migration work is authorized by this decision.
- Lightweight local persistence may be proposed for the first implementation if needed.
- Any DB/schema/migration task requires a separate explicit owner approval with target and scope.

**Status:** Resolved for scaffold planning. Database implementation remains blocked until separate owner approval.

## Remaining guardrails

- No application code without separate implementation approval.
- No dependency installation without separate approval.
- No database schema/migrations without separate explicit owner approval.
- No ADR/canon/roadmap changes from these decisions.
- No production DB.
- No merge, push, rebase or deployment.
