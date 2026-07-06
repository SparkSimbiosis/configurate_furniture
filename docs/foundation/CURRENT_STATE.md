# Current State

**Status:** Proposed foundation pack; partial verifier report completed, feature commit pending at document update time.

## Current phase

Foundation synthesis and architecture decision preparation. No application implementation has started.

## Completed in this branch

- repository source inventory;
- preflight checks before baseline;
- immutable baseline commit of source files plus `.gitignore`;
- isolated feature branch and worktree;
- product brief, research synthesis and MVP scope;
- architecture options, target architecture, domain map, source-of-truth, status models, versioning and data contracts;
- UX principles, information architecture and core flows;
- security baseline, test strategy, acceptance criteria and validation gates;
- ten proposed ADRs;
- evidence source register, evidence matrix, weak-evidence/contradiction register and decision status register.

## Verification status

Independent verifier ran but did not complete a full review. The factual report is saved at [FOUNDATION_VERIFICATION_REPORT](../verification/FOUNDATION_VERIFICATION_REPORT.md) with verdict `INCOMPLETE / NOT VERIFIED`.

Verifier findings:

- CRITICAL: 0
- HIGH: 0
- MEDIUM: 1
- LOW: 2
- blocking findings: 0

Resolved after verifier:

- FV-001: clarified that PostgreSQL is a proposed architecture recommendation, not an owner-accepted database product/version.

Unresolved verifier limitations:

- the verifier report is partial;
- full source-to-claim verification was not completed by the sub-agent;
- local consistency gates were completed by the primary agent after the partial verifier report.

## Verified facts

- Exactly three baseline source materials existed before Foundation Pack creation.
- The generic deep-research Markdown is not a furniture/domain research result.
- `Project Data Model Specification.txt` requires strict validated configuration, deterministic calculation, version metadata, source-of-truth separation and phased development.
- The CRM PDF contains useful domain research but mixes source quality and overstates some implementation/product recommendations.
- No production code, database migration or existing website implementation exists in the repository.

## Proposed decisions

- custom focused core rather than third-party CRM/ERP foundation;
- modular monolith before services;
- relational workflow state plus schema-validated JSONB configuration versions;
- customer configuration is not engineering specification;
- copy-on-write immutable versions for submitted/frozen/sent artifacts;
- estimate, quote and future order/contract evidence are separate;
- one vertical MVP with production/accounting/CNC deferred;
- file/document storage abstraction;
- official accounting outside custom core;
- security baseline now, final auth/session deferred.

## Accepted decisions

None. Owner approval is still required for all architecture and implementation decisions.

## Open owner questions

1. Which furniture type and real construction rules form the MVP fixture?
2. Which jurisdiction, currency, tax and rounding policies apply?
3. What evidence legally constitutes customer approval?
4. Is the system single-company/single-workspace or multi-tenant?
5. Which roles may see internal cost and margin?
6. Which identity/session mechanism and recovery policy are acceptable?
7. What public website/hosting environment must integrate with the system?
8. Which object/file storage target and retention policy apply?
9. What response-time, conversion and quote-lead-time targets define success?
10. Does production/MRP need to arrive early enough to reconsider an ERP-first path?

## Risks

- source set is thinner than the task brief implied;
- no user interviews, current-process observation or real sample project was supplied;
- no legal review of quote/order/approval semantics;
- no validated furniture formula/catalog fixture;
- framework recommendation in the PDF lacks team and hosting evidence;
- open-source candidates have not undergone dependency/security/engineering review;
- owner acceptance is still required for all ADRs.

## Not started

- application code, database schema and migrations;
- framework selection;
- UI visual design/prototype;
- production infrastructure;
- migration/import from current business data;
- ERP/accounting/payment integrations;
- BOM, procurement, production, nesting and CNC.

## Current constraints

- no push, merge, rebase, deployment, database commands or external-service mutations;
- no dependency installation or application code;
- no changes to source research files;
- no project evidence contamination from environment-side Codex config repair;
- feature commit only after verifier and required corrections.

## Next recommended task after this branch

Owner architecture review: accept, modify, reject or defer ADR-001 through ADR-010, answer the blocking questions above, then freeze Slice 1 requirements in a new isolated task/branch.
