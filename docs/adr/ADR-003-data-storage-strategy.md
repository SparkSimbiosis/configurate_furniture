# ADR-003 — Relational state plus schema-validated JSONB versions

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The configurator needs portable structured project state, while CRM workflows require relational identity, ownership, status, money, tasks and document metadata.

## Evidence

- `Project Data Model Specification.txt`, §§3-4, says JSON is the portable data contract but not the place for business logic.
- `Project Data Model Specification.txt`, §13, distinguishes relational columns from JSONB.
- `Project Data Model Specification.txt`, §19, prohibits one unvalidated JSON object and mixed user/computed data.

## Proposed Decision

Use relational tables for identities, relationships, workflow, money and audit metadata. Use schema-validated JSONB only for immutable/versioned configuration documents and limited external payload receipts.

## Rejected Alternatives

- **Relational-only configuration:** rejected because the source explicitly requires portable configuration JSON.
- **JSON-heavy application state:** rejected because workflow/status/money/access need relational constraints and queryable metadata.

## Consequences

- Every JSONB document needs schema version and validation.
- Queryable/searchable values must be duplicated deliberately as relational metadata where needed.
- JSONB is not an escape hatch for unmodeled business logic.

## Owner approval required

- final database product/version;
- JSON schema governance process;
- migration/compatibility policy.
