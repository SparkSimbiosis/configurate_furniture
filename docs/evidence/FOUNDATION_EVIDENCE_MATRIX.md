# Foundation Evidence Matrix

**Status:** Evidence pack. This file links substantial recommendations to source evidence and decision status.

## Status legend

- `Evidence`: directly supported by a baseline source.
- `Inference`: architecture interpretation derived from evidence.
- `Proposed Decision`: recommended by this Foundation Pack, not owner-accepted.
- `Requires Owner Approval`: cannot be implemented without explicit owner approval.
- `Accepted Decision`: none in this Foundation Pack.

## Matrix

| ID | Topic | Type | Source file / section | Confirmed fact | Architectural interpretation | Confidence | Decision status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E-001 | Portable Project JSON | Evidence | `Project Data Model Specification.txt`, §§3-4, 11 | Furniture configuration should have serialized, validated JSON representation. | Use JSON as data contract, not as logic container. | HIGH | Proposed Decision |
| E-002 | Strict schema | Evidence | Data spec §4.1, §9.1 | Project JSON must not be arbitrary and must pass schema validation. | Versioned schema validation is mandatory before processing. | HIGH | Proposed Decision |
| E-003 | Input vs derived data | Evidence | Data spec §4.2, §§5.1-5.3 | User input and computed engineering/production data are separate levels. | Do not treat customer configuration as engineering specification. | HIGH | Proposed Decision |
| E-004 | Deterministic calculations | Evidence | Data spec §4.3, §12, §19 | Same inputs and rules should reproduce same outputs; UI formulas and AI final dimensions are forbidden. | Calculation engine must be deterministic and testable. | HIGH | Proposed Decision |
| E-005 | Units | Evidence | Data spec §4.4, examples use `mm` | Units must be explicit. | All contracts need units and conversion policy. | HIGH | Proposed; exact unit policy Requires Owner Approval |
| E-006 | Version metadata | Evidence | Data spec §4.5 | `schemaVersion`, `engineVersion`, `rulesetVersion`, `catalogVersion` are distinct. | Artifact versions must reference schema/rules/catalog used to compute them. | HIGH | Proposed Decision |
| E-007 | Storage split | Evidence | Data spec §13 | Relational columns and JSONB have different uses. | Use relational state plus schema-validated JSONB versions. | HIGH | Proposed; DB product Requires Owner Approval |
| E-008 | Files outside JSON | Evidence | Data spec §14 | Files belong in file/object storage with metadata references in JSON. | Use document/file storage abstraction. | HIGH | Proposed; provider Requires Owner Approval |
| E-009 | Source of truth | Evidence | Data spec §15 | Source truth combines input configuration, templates, rules, catalogs and confirmed overrides. | Generated BOM/visual/PDF are derived or operational baselines with provenance. | HIGH | Proposed Decision |
| E-010 | Snapshots | Evidence | Data spec §16; CRM PDF pp. 6-8 | Historical state must be preserved. | Submitted/frozen/sent artifacts are copy-on-write immutable versions. | HIGH | Proposed Decision |
| E-011 | Architectural prohibitions | Evidence | Data spec §19 | Prohibits unvalidated mega-JSON, UI formulas, generated details as sole truth, premature CNC. | These become `Not Now` and quality gates. | HIGH | Proposed Decision |
| E-012 | Phased furniture development | Evidence | Data spec §§20-21 | First implementation should start with a parametric carcass and grow toward visualization/manufacturing. | MVP needs one validated furniture type, not universal CAD/CAM. | MEDIUM/HIGH | Requires Owner Approval for exact fixture |
| E-013 | CRM lifecycle | Evidence | CRM PDF pp. 4-6 | Lead/customer/project workflow is a core domain. | Model lead qualification and project workspace separately. | MEDIUM | Proposed Decision |
| E-014 | Estimate and quote workflow | Evidence | CRM PDF pp. 7-8 | Estimate/quote/document flow is central. | Separate internal `EstimateVersion` from customer-facing `QuoteVersion`. | MEDIUM/HIGH | Proposed; legal semantics Require Owner Approval |
| E-015 | BOM/procurement | Evidence | CRM PDF pp. 7-8; data spec §§5-6, 21 | Production/procurement need deeper structures than sales. | Defer BOM/procurement to future contexts with version references. | HIGH | Proposed Decision |
| E-016 | Tasks/timeline | Evidence | CRM PDF pp. 8-11 | Tasks, reminders and activity timeline support operations. | MVP should include next action and timeline around the project workflow. | MEDIUM | Proposed Decision |
| E-017 | UX screens | Evidence | CRM PDF p. 11 | Lead inbox, project workspace, timeline and version comparison are proposed by research. | Treat as UX hypotheses needing user validation. | MEDIUM | Proposed; visual design Requires Owner Approval |
| E-018 | Backend modularity | Evidence | CRM PDF pp. 10-12; task principles | Modular backend recommended; source has no scale proof for microservices. | Use modular monolith first. | HIGH | Proposed Decision |
| E-019 | Technology stack | Evidence | CRM PDF pp. 12, 16-17 | PDF recommends TypeScript/NestJS/Next.js. | Framework selection remains under-evidenced and deferred. | HIGH that evidence is insufficient | Requires Owner Approval |
| E-020 | Auth/permissions | Evidence | CRM PDF pp. 13, 15-16 | Auth, roles and security concerns exist; PDF proposes mechanisms. | Define security baseline now; final auth/session is deferred. | HIGH for need; LOW for mechanism | Requires Owner Approval |
| E-021 | Accounting boundary | Evidence | CRM PDF pp. 8-10; user constraints | Operational payment/document concerns exist, but official accounting is legally sensitive. | Keep statutory accounting outside core; use future adapters only after approval. | MEDIUM/HIGH | Requires Owner Approval |
| E-022 | ERP/CRM candidates | Evidence + weak evidence | CRM PDF pp. 1-3; targeted external repository checks | Third-party systems have useful capabilities but no verified furniture-core fit. | Reject third-party app as foundation; keep as reference/reserve. | MEDIUM | Proposed Decision |
| E-023 | WoodworkingShop reuse | Evidence + weak evidence | CRM PDF pp. 12,16; external repo inspection | Candidate has relevant algorithms but hard-coded domain constants and low production evidence. | Reference only; no module adoption. | MEDIUM | Rejected for direct module reuse now |
| E-024 | Invoice snapshot pattern | Evidence | External invoice-builder repository documentation | Historical invoice/quote exports snapshot master data. | Supports immutable commercial artifact pattern, not product fit. | MEDIUM | Reference only |
| E-025 | Generic research guide | Evidence of method only | `deep-research-report (1).md` | Provides broad research workflow ideas, not furniture-specific findings. | Do not use it as product/domain evidence. | HIGH | Rejected as research result |

## Accepted decisions

None. The baseline git commit is a repository history fact, not an architecture acceptance.
