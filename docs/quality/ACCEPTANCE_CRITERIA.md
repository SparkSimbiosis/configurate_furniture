# Acceptance Criteria

**Status:** Proposed. These criteria define readiness gates for the next implementation planning step.

## Foundation Pack acceptance

The Foundation Pack is acceptable when:

- every substantial recommendation has a source reference or is marked as inference;
- no third-party CRM/ERP is accepted as foundation;
- all owner-dependent decisions are marked `Requires Owner Approval`;
- MVP scope and `Not Now` are consistent across foundation, UX, architecture and ADR files;
- source-of-truth, status model and versioning rules do not contradict each other;
- verifier report exists and CRITICAL/HIGH findings are resolved or explicitly owner-blocked;
- feature commit is separate from baseline commit.

## MVP product acceptance

The MVP should be accepted only if it can demonstrate:

- public submission captured idempotently;
- lead qualification and conversion into a customer/project;
- one simple configurable furniture item;
- submitted configuration snapshot with schema/version metadata;
- frozen estimate version linked to the exact configuration;
- sent quote version with immutable document metadata;
- task/follow-up and activity timeline;
- clear exclusion of production/CNC/accounting scope.

## Slice 1 acceptance — Intake and qualification

| Criterion | Status |
| --- | --- |
| Public submission contract is frozen. | Requires Owner Approval |
| Required consent/contact fields are named. | Requires Owner Approval |
| Idempotency behavior is specified. | Proposed |
| Lead status transitions are specified. | Proposed |
| Duplicate/spam/incomplete handling is specified. | Proposed |
| Audit event fields are specified. | Proposed |
| Security baseline is approved enough to implement. | Requires Owner Approval |

## Slice 2 acceptance — Configuration to quote

| Criterion | Status |
| --- | --- |
| Initial furniture type is named. | Requires Owner Approval |
| Configuration schema fixture exists. | Requires Owner Approval |
| Units and validation rules are named. | Proposed |
| Catalog/pricing policy is named. | Requires Owner Approval |
| Estimate/quote versioning is specified. | Proposed |
| Customer approval evidence is defined. | Requires Owner Approval |
| PDF/document storage target is selected. | Requires Owner Approval |

## Non-acceptance triggers

Do not begin implementation if:

- owner has not dispositioned ADR-001 through ADR-010;
- authentication/session approach remains unapproved;
- MVP furniture fixture is absent;
- pricing/tax/currency policy is absent;
- current website integration target is unknown;
- production/CNC/accounting requirements are being smuggled into MVP;
- any CRITICAL verifier finding remains unresolved.
