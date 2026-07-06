# ADR-010 — Security baseline; auth and permissions deferred

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The platform handles PII, commercial terms, cost/margin, documents and future production data. The PDF proposes authentication/permission ideas, but mechanism choice is under-evidenced.

## Evidence

- CRM PDF pp. 13, 15-16 discusses security, roles and JWT-cookie style authentication.
- `Project Data Model Specification.txt`, §§15-16, requires traceability and historical integrity.
- User constraints explicitly forbid accepting auth/session strategy without owner approval.

## Proposed Decision

Adopt the security baseline as a requirement set, but defer the final auth/session strategy and permission matrix until owner decisions and threat model exist.

## Rejected Alternatives

- **Accept JWT cookies now:** rejected as premature mechanism choice.
- **UI-only permissions:** rejected because cost/margin and project access need service/data enforcement.
- **Anonymous internal operations:** rejected because auditability requires actor identity.

## Consequences

- Future implementation must enforce authorization in services/data access.
- Public intake is a separate trust zone.
- Role/access policy is a blocker for implementation planning.

## Owner approval required

- session/auth mechanism;
- password/MFA/recovery policy;
- role names and record-level access;
- cost/margin visibility;
- retention/privacy policy.
