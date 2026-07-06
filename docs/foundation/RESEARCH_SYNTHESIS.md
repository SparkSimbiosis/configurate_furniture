# Research Synthesis

**Status:** Proposed
**Review date:** 2026-07-06
**Scope:** synthesis of the three repository sources plus targeted primary-source verification of high-impact open-source claims.

## 1. Source inventory and quality

| File | Purpose | Topics | Freshness | Reliability | Use |
| --- | --- | --- | --- | --- | --- |
| [deep-research-report (1).md](<../../deep-research-report (1).md>) | Generic guide for conducting research | methods, tools, report structure | Mentions 2025–2026 examples | **LOW CONFIDENCE**: no exact links; not domain-specific | Method reminder only; **not a research result** |
| [Project Data Model Specification.txt](<../../Project Data Model Specification.txt>) | Internal initial architecture specification | Project JSON, parametric model, rules, parts, versioning | Version 0.1, dated by content to 2026-07 | **HIGH CONFIDENCE for owner intent**, **NOT VERIFIED externally** | Normative input to configurator boundary; challenged where it overreaches MVP |
| [Архитектура_CRM_мебельного_бизнеса.pdf](<../../Архитектура_CRM_мебельного_бизнеса.pdf>) | CRM/backend/open-source research report | lifecycle, domain model, estimates, BOM, procurement, architecture, UX | Sources and product versions include 2026 | **MEDIUM** for domain framing; **LOW/MEDIUM** for product selection | Evidence and hypotheses, never automatic decisions |
| FOUNDATION SYNTHESIS PROMPT | Task brief | required outputs and gates | 2026-07-06 session | Instruction, not evidence | Defines scope and precedence |

No existing implementation, website source, enterprise CAD/CAM report or separate configurator research was present. Claims that those materials existed in the task brief do not match the actual inventory.

## 2. Research quality assessment

### Generic research guide

- Completeness: adequate as a general checklist, low relevance.
- Sources: names standards and services but supplies no exact citations.
- Code/license analysis: none.
- Verdict: **NOT VERIFIED / prompt-like supporting material**.

### Project Data Model Specification

- Completeness: strong conceptual coverage from user intent through manufacturing outputs.
- Strength: explicit input/derived separation, versions, units and source-of-truth rules.
- Gaps: no external citations, no physical validation of furniture formulas, no catalog governance, no compatibility/migration policy details.
- Verdict: **HIGH CONFIDENCE as internal requirement; MEDIUM as proposed architecture**.

### CRM architecture PDF

- Completeness: broad and useful, with 53 source links and concrete domain proposals.
- Source mix: official docs/repositories, vendor marketing, consultancies and secondary comparison sites.
- Code analysis: asserted for some repositories, but the report contains no reproducible checkout, commit SHA or test evidence.
- License/activity: several claims are correct, but NocoBase is materially more restrictive than “MIT/AGPL”; Twenty includes AGPL and commercially marked files; the old YetiForce repository is archived.
- Delivery estimate: “6–10 weeks” has no staffing, capacity or estimation evidence.
- Verdict: **MEDIUM CONFIDENCE for workflows and boundaries; LOW CONFIDENCE for foundation ranking, reuse effort and schedule**.

## 3. Contradictions and resolutions

| Conflict | Sources | Resolution |
| --- | --- | --- |
| PDF excludes configurator from MVP; task brief requires one simple configurable item | PDF pp. 13–14 vs task brief | Include simple customer configurator; exclude engineering BOM/CAM |
| PDF treats Quote as source of truth; task distinguishes Quote and Order | PDF p. 6 vs task brief | `QuoteVersion` is evidence of an offer; confirmed `OrderVersion`/contract is the commercial commitment |
| PDF calls Engineering BOM absolute source; data spec says generated data is derived | PDF p. 6 vs data spec §§5,15 | Approved engineering configuration + ruleset/catalog versions is reproducible source; approved BOM is immutable operational baseline, not independent design truth |
| PDF freezes configuration when estimate is created | PDF p. 6 | Submitted configuration version is already immutable; further change creates a new version. Estimate references an exact version |
| PDF requires Redis for idempotency | PDF p. 10 | MVP may use a transactional unique idempotency record in PostgreSQL; Redis is optional optimization |
| PDF recommends porting WoodworkingShop math | PDF pp. 12,16 | Downgrade to evaluation/reference: code contains hard-coded domain constants and lacks evidence of production validation |
| PDF fixes TypeScript/NestJS/Next.js as “ideal” | PDF pp. 12,16–17 | Modular-monolith and contract decisions are proposed; framework selection remains a later ADR after team/hosting constraints |
| PDF proposes JWT cookies as default auth | PDF p. 15 | Prefer server-managed session for a single internal web app; final auth mechanism requires threat model and owner approval |

## 4. Findings

### FND-001 — Product and enterprise boundary

**FACT:** Sources consistently separate sales, project/configuration, commercial documents and later production.
**EVIDENCE:** CRM PDF pp. 4–10; data specification §§5–6.
**INTERPRETATION:** One universal status/table would erase different ownership and lifecycle semantics.
**OPTIONS:** ERP-first; CRM-first; custom core; hybrid custom core plus external systems.
**RECOMMENDATION:** Hybrid product strategy with a custom modular-monolith core and external official accounting.
**CONFIDENCE:** HIGH for separation, MEDIUM for implementation strategy.
**RISKS:** business may need MRP earlier than current scope assumes.

### FND-002 — Parametric model, templates and composition

**FACT:** The internal spec defines `Project`, `FurnitureItem`, `Component`, `Part`, versioned templates and explicit overrides.
**EVIDENCE:** data specification §§6–8, 20–23.
**INTERPRETATION:** A furniture type should compose reusable components/rules instead of receiving a bespoke engine.
**OPTIONS:** free-form JSON; per-product forms; typed template/component model.
**RECOMMENDATION:** typed template/component model with explicit provenance (`default`, `override`, `derived`).
**CONFIDENCE:** HIGH as project intent; MEDIUM until one real product is modeled.
**RISKS:** premature universal modeling and unvalidated construction assumptions.

### FND-003 — Project JSON and computed data

**FACT:** The spec requires a portable validated configuration and separates user input from computed engineering data.
**EVIDENCE:** data specification §§3–5, 11–15.
**INTERPRETATION:** JSONB is appropriate for immutable configuration documents, not for every business entity or business logic.
**OPTIONS:** relational-only; JSON-heavy; hybrid.
**RECOMMENDATION:** hybrid: relational identity/workflow + schema-validated JSONB versions.
**CONFIDENCE:** HIGH.
**RISKS:** schema drift, oversized documents, querying derived fields as if canonical.

### FND-004 — Rule engine and deterministic calculations

**FACT:** Same configuration plus template/ruleset/catalog versions must reproduce the same result; AI is not a manufacturing calculator.
**EVIDENCE:** data specification §§4.3, 12, 15, 19.
**INTERPRETATION:** calculations need pure deterministic functions, named rules, units and golden fixtures.
**OPTIONS:** UI formulas; generic expression DSL; code-based rule modules.
**RECOMMENDATION:** begin with typed code-based deterministic rules; introduce a DSL only after rule authoring needs are observed.
**CONFIDENCE:** HIGH.
**RISKS:** hidden tolerances and catalog assumptions.

### FND-005 — Visualization

**FACT:** The data spec places visual output after the engineering model; the researched WoodworkingShop repository demonstrates client-side derived views.
**EVIDENCE:** data specification §§5,12,23; WoodworkingShop official repository.
**INTERPRETATION:** visual geometry must not become a parallel editable truth.
**OPTIONS:** store mesh; store scene commands; derive preview.
**RECOMMENDATION:** derive the MVP preview from configuration; later derive production visualization from computed engineering model.
**CONFIDENCE:** HIGH for the principle, MEDIUM for future geometry implementation.
**RISKS:** MVP preview may visually imply manufacturability.

### FND-006 — Versioning and snapshots

**FACT:** Both substantive sources require historical versions; invoice-builder independently demonstrates snapshotting referenced master data per invoice/quote.
**EVIDENCE:** data specification §16; CRM PDF pp. 6–7; invoice-builder official README.
**INTERPRETATION:** mutable aggregate metadata and immutable content versions must be separate concepts.
**OPTIONS:** audit-only edits; copy-on-write versions; event sourcing.
**RECOMMENDATION:** explicit copy-on-write versions with hashes and provenance; no event sourcing in MVP.
**CONFIDENCE:** HIGH.
**RISKS:** inconsistent freeze points across artifacts.

### FND-007 — CRM and ERP candidates

**FACT:** ERPNext/Odoo provide broad operations; CRM products provide sales primitives; none is evidenced as a drop-in furniture configurator/engineering core.
**EVIDENCE:** CRM PDF pp. 1–3; official ERPNext, Odoo, Twenty and EspoCRM repositories/docs.
**INTERPRETATION:** breadth is not evidence of lower integration cost.
**OPTIONS:** fork an ERP/CRM; integrate it as a bounded external system; build focused core.
**RECOMMENDATION:** no third-party application as code foundation. Keep ERPNext as a future external/reserve option if MRP becomes the dominant need.
**CONFIDENCE:** MEDIUM.
**RISKS:** custom core recreates commodity CRM features; no comparative proof-of-concept was run.

### FND-008 — Estimates and quotations

**FACT:** cost and customer price have different visibility; referenced prices must be snapshotted; sent offers must not change.
**EVIDENCE:** CRM PDF pp. 7–8; invoice-builder README; task brief.
**INTERPRETATION:** `EstimateVersion` is an internal calculation; `QuoteVersion` is an external presentation/offer.
**OPTIONS:** one document; linked mutable documents; immutable version chain.
**RECOMMENDATION:** separate version chains; sent quote references one frozen estimate and stores rendered bytes/hash.
**CONFIDENCE:** HIGH.
**RISKS:** tax/legal semantics and approval evidence are owner-dependent.

### FND-009 — BOM, suppliers and procurement

**FACT:** production needs a different, deeper structure than sales; procurement consumes approved needs and records actual cost.
**EVIDENCE:** CRM PDF pp. 7–8; data specification §§5–6,21.
**INTERPRETATION:** BOM/procurement are future bounded contexts, not extra columns on the MVP estimate.
**OPTIONS:** implement now; model contracts only; delegate to ERP later.
**RECOMMENDATION:** define future IDs/version references now; do not implement BOM/procurement in MVP.
**CONFIDENCE:** HIGH for deferral, MEDIUM for future ownership.
**RISKS:** later ERP integration may require mapping between internal engineering IDs and external item masters.

### FND-010 — Documents and files

**FACT:** binary files should not be embedded in configuration JSON; generated documents need metadata and version identity.
**EVIDENCE:** data specification §14; CRM PDF p. 8.
**INTERPRETATION:** database owns metadata and integrity hash; object/file storage owns bytes.
**OPTIONS:** database blobs; filesystem; object storage.
**RECOMMENDATION:** storage abstraction with immutable object key per `DocumentVersion`; target provider deferred.
**CONFIDENCE:** HIGH for boundary, LOW for provider choice.
**RISKS:** orphaned objects, malware, unauthorized URLs, retention mismatch.

### FND-011 — Tasks, reminders and operational finance

**FACT:** tasks/next actions reduce lost work; operational payment tracking differs from statutory accounting.
**EVIDENCE:** CRM PDF pp. 8–10; task brief.
**INTERPRETATION:** task/timeline belongs in core; fiscal/accounting logic does not.
**OPTIONS:** manual tasks only; generic automation engine; staged rules.
**RECOMMENDATION:** manual tasks plus a few explicit domain reactions; no generic workflow builder in MVP.
**CONFIDENCE:** HIGH.
**RISKS:** notification fatigue; ambiguous payment correction semantics.

### FND-012 — UI/UX

**FACT:** research proposes lead inbox, project workspace, timeline and version comparison; no user interviews or usability tests are provided.
**EVIDENCE:** CRM PDF p. 11.
**INTERPRETATION:** these are plausible hypotheses, not validated UX requirements.
**OPTIONS:** entity-centric screens; workflow-centric inbox/workspace.
**RECOMMENDATION:** workflow-centric IA, tested with actual users before visual refinement.
**CONFIDENCE:** MEDIUM.
**RISKS:** role-specific information density and mobile needs are unknown.

### FND-013 — Backend architecture

**FACT:** current scope needs transactions across related modules and has no independent scale evidence.
**EVIDENCE:** CRM PDF pp. 10–12; task brief principle 1.
**INTERPRETATION:** network distribution would add failure modes without product evidence.
**OPTIONS:** monolith; modular monolith; microservices.
**RECOMMENDATION:** one deployable modular monolith, one transactional database, explicit module APIs/events.
**CONFIDENCE:** HIGH.
**RISKS:** module boundaries may be ceremonial without dependency checks.

### FND-014 — Technology stack

**FACT:** PDF recommends TypeScript/NestJS/Next.js, but provides no team-skills, hosting or prototype evidence.
**EVIDENCE:** CRM PDF pp. 12,16–17.
**INTERPRETATION:** the architecture does not require that exact framework combination.
**OPTIONS:** full TypeScript; Python backend + TS frontend; platform/low-code.
**RECOMMENDATION:** defer framework selection; require typed contracts, transactions, JSON validation and testability regardless of stack.
**CONFIDENCE:** HIGH that evidence is insufficient; LOW for any stack choice.
**RISKS:** treating ecosystem popularity as a domain decision.

### FND-015 — Security, auth and permissions

**FACT:** platform holds PII, pricing/margin and immutable commercial records; PDF proposes JWT cookies and mixed RBAC/record access.
**EVIDENCE:** CRM PDF pp. 13,15–16; task brief ADR-010.
**INTERPRETATION:** authorization is domain logic, not merely UI hiding.
**OPTIONS:** server session; cookie-bound token; external identity provider.
**RECOMMENDATION:** security baseline now; final auth/session and permission matrix require owner approval before implementation.
**CONFIDENCE:** HIGH for need, LOW for mechanism.
**RISKS:** horizontal access, margin disclosure, session theft and insecure public ingestion.

## 5. Open-source reuse decisions

Verification is intentionally bounded. “Activity” means public repository/release evidence observed on 2026-07-06, not a security or maintainability guarantee.

| Candidate | Category / license / activity | Relevant capability | Reuse model and rewrite | Risk / complexity | Decision |
| --- | --- | --- | --- | --- | --- |
| Twenty | CRM; mostly AGPL-3.0 with commercially marked files; very active | modern CRM objects, views, workflows, TS/Nest/React patterns | Study UX/contracts; direct code reuse needs license review | copyleft/commercial boundaries; large platform / High | **REFERENCE** |
| EspoCRM | CRM; AGPL-3.0; active | leads, opportunities, metadata customization, REST | UX/domain reference; integration or fork would require extensive custom engineering | PHP/custom frontend, AGPL / High | **REFERENCE** |
| Odoo Community | ERP; LGPL-3.0 per official docs; active | sales, inventory, manufacturing ecosystem | Potential future external integration; not configurator core | edition boundaries, customization/upgrade cost / High | **REJECT as foundation; REFERENCE** |
| ERPNext | ERP/MRP; GPL-3.0; active | BOM, work orders, procurement, accounting | Future external/reserve operations system; mapping layer required | Frappe coupling, GPL, domain fit / High | **REFERENCE / RESERVE OPTION** |
| SuiteCRM | CRM; AGPL-3.0; active 7.x | mature CRM concepts | No direct reuse planned | legacy architecture, copyleft / High | **REJECT** |
| Dolibarr | ERP/CRM; GPL-3+; active | quotes, orders, stock, manufacturing | Reference only | broad PHP suite, mapping/upgrade cost / High | **REJECT as foundation** |
| Axelor | ERP/low-code; AGPL reported by PDF, not independently verified here | broad ERP workflow | No reuse without a separate evaluation | weak evidence in current pack / High | **REJECT pending research** |
| YetiForce | CRM; license not reverified; cited repository archived/moved | CRM workflow | None | stale citation and uncertain license / High | **REJECT** |
| Corteza | low-code; Apache-2.0; active | RBAC, structured apps, workflows | Possible throwaway prototype/reference | platform mismatch for engineering core / Medium | **REFERENCE** |
| NocoBase | no-code; Apache-2.0 plus overriding supplementary terms; active | data model, permissions, workflows | No code foundation without legal review | branding/SaaS restrictions; plugin dependence / High | **REJECT as foundation** |
| Monica | personal CRM; AGPL reported | relationship UX | None | wrong product scope / Low | **REJECT** |
| Metasfresh | ERP; GPL-2.0 reported, not reverified | ERP/manufacturing | None without new evaluation | stack/complexity/evidence gap / High | **REJECT** |
| WoodworkingShop | configurator; MIT; active but very small adoption | pure TS calculations, preview, cut optimizer, DXF/G-code examples | Inspect algorithms/tests; rewrite/validate formulas and contracts before any adoption | hard-coded construction constants; no production validation / High | **REFERENCE; MODULE CANDIDATE NOT APPROVED** |
| invoice-builder | invoicing; MIT; active | master-data snapshots, immutable historical docs, PDF UX | Reuse concepts/tests; adapt domain model rather than copy app | desktop/offline orientation / Medium | **REFERENCE** |
| Klickbee CRM | CRM; AGPL-3.0; young, one public release observed | Next.js feature organization, simple deal flow | Architecture/UX reference only | maturity and copyleft / Medium/High | **REFERENCE** |
| full-stack-fastapi-template | application template; MIT reported | deployment/auth/CRUD patterns | Reassess only after stack decision | template is not product architecture / Medium | **REFERENCE** |
| jmedia65/fastapi-react-full-stack | tutorial; MIT reported, not reverified | educational patterns | None | tutorial evidence only / Medium | **REJECT for reuse** |
| quotation-agent | experimental AI quotation; MIT reported, low activity | pricing UI experiments | None in deterministic pricing path | nondeterminism and low evidence / High | **REJECT** |
| ShravaniSathe/bom | BOM demo; license/activity not verified | hierarchical BOM example | None without code/license review | weak evidence / High | **REJECT pending research** |
| Frappe CRM | CRM candidate appearing only in task example | CRM primitives | Not evaluated because no research result was supplied | evidence absent | **NOT EVALUATED** |

### Use as foundation

None of the third-party applications. Proposed foundation is the project's own modular-monolith codebase.

### Reuse as module

No module is approved yet. WoodworkingShop algorithms are evaluation candidates only after license pinning, commit pinning, engineering review and isolated fixtures.

### Learn from

Twenty/EspoCRM (CRM UX and metadata), ERPNext (BOM/MRP concepts), invoice-builder (snapshots/documents), WoodworkingShop (algorithm decomposition), Corteza (permissions/workflows).

### Reject

Forking a full ERP/CRM, copying experimental quotation AI, or importing manufacturing code without deterministic validation.

## 6. External primary sources checked

- https://github.com/twentyhq/twenty and its `LICENSE`
- https://github.com/espocrm/espocrm
- https://github.com/frappe/erpnext
- https://www.odoo.com/documentation/19.0/legal/licenses.html
- https://github.com/nocobase/nocobase and its `LICENSE.txt`
- https://github.com/cortezaproject/corteza
- https://github.com/Dolibarr/dolibarr
- https://github.com/SuiteCRM/SuiteCRM
- https://github.com/YetiForceCompany/YetiForceCRM
- https://github.com/RajwanYair/WoodworkingShop, including `src/engine/cut-optimizer.ts` and `dimensions.ts`
- https://github.com/piratuks/invoice-builder
- https://github.com/Klickbee/klickbee-crm

No claim above should be read as legal advice or a completed dependency due-diligence review.
