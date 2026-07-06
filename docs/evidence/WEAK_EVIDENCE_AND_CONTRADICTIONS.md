# Weak Evidence and Contradictions

**Status:** Required risk register for the Foundation Pack.

## Contradictions resolved in this pack

| ID | Conflict | Source evidence | Resolution | Remaining risk |
| --- | --- | --- | --- | --- |
| C-001 | PDF de-emphasizes configurator in MVP while task requires a simple configurator. | CRM PDF pp. 13-14; owner task scope. | Include one simple customer configurator; exclude engineering/CNC. | Exact furniture type and depth require owner approval. |
| C-002 | PDF treats quote as source of truth; task separates quote/order. | CRM PDF p. 6; owner task constraint. | `QuoteVersion` is offer evidence; future `OrderVersion`/approval is commitment. | Legal semantics unknown. |
| C-003 | PDF calls Engineering BOM source of truth; data spec says generated data is derived. | CRM PDF p. 6; data spec §15. | Approved BOM may be immutable operational baseline but keeps provenance to inputs/rules/catalog. | Future engineering workflow not designed. |
| C-004 | PDF freezes configuration at estimate creation; data spec requires immutable submitted versions. | CRM PDF p. 6; data spec §§4.5, 16. | Submitted configuration is immutable; estimate references exact version. | UX must prevent accidental edits. |
| C-005 | PDF names Redis for idempotency. | CRM PDF p. 10. | MVP can use transactional idempotency record; Redis remains optional optimization. | Throughput requirements absent. |
| C-006 | PDF recommends TypeScript/NestJS/Next.js as ideal. | CRM PDF pp. 12, 16-17. | Defer framework choice; preserve architectural requirements. | Team/hosting constraints unknown. |
| C-007 | PDF suggests JWT-cookie auth path. | CRM PDF p. 15. | Defer auth/session; define security baseline only. | Threat model and role matrix absent. |

## Weak evidence

| ID | Claim area | Weakness | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| W-001 | Product workflow | No current-process observation, user interviews or sample orders. | UX and MVP flows may miss actual business bottlenecks. | Owner review plus sample fixture before implementation. |
| W-002 | Furniture formulas | No real product catalog, hardware catalog or construction tolerances. | Configurator depth cannot be safely specified. | Freeze one furniture type and golden fixture. |
| W-003 | Technology stack | PDF recommends a stack without team/hosting/ops evidence. | Premature implementation decision risk. | ADR defers final stack. |
| W-004 | OSS candidates | No reproducible checkout, security audit, dependency review or POC. | Reuse effort/license risk unknown. | Reference only; separate due diligence before reuse. |
| W-005 | Legal/commercial semantics | No jurisdiction, tax, currency, approval evidence or terms. | Quote/order/payment logic may be wrong. | Owner/legal approval required. |
| W-006 | Security model | No tenancy/access policy or threat model. | Authorization design could leak customer/margin data. | Security baseline plus owner gate. |
| W-007 | Current website | No website source, hosting or analytics. | Intake integration assumptions may be wrong. | Provide current site constraints before Slice 1. |
| W-008 | Delivery estimate | PDF schedule lacks staffing/capacity assumptions. | Timeline cannot be trusted. | Do not use schedule as planning evidence. |

## Blocked owner decisions

- final frontend/backend framework stack;
- auth/session strategy;
- tenant/workspace model;
- role and cost-visibility matrix;
- official accounting system/integration;
- jurisdiction, tax, currency and quote approval semantics;
- production/CNC scope and timing;
- MVP furniture type and configurator depth;
- external paid services.
