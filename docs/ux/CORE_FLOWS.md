# Core UX Flows

**Status:** Proposed. These flows define MVP behavior hypotheses; they do not approve application implementation.

## Flow 1 — Public submission to lead

| Step | Evidence | Proposed behavior | Failure handling |
| --- | --- | --- | --- |
| Visitor opens product/configurator entry | PDF p. 11 | Explain that preview/price is preliminary. | If configurator unavailable, allow basic lead form. |
| Visitor enters contact and product intent | PDF pp. 4-6 | Validate required contact and consent fields. | Reject invalid/spam-like submissions before lead creation. |
| Visitor submits optional configuration | Data spec §§4-6, 11 | Store submitted configuration as immutable version. | If config invalid, store lead with validation summary but do not create estimate. |
| System accepts submission idempotently | Architecture principle from PDF p. 10, modified for PostgreSQL | Unique idempotency key plus request hash. | Duplicate request returns same accepted result. |
| Manager sees lead inbox item | PDF p. 11 | Show source, contact, product intent, configuration presence and next action. | Flag incomplete/duplicate/spam candidates. |

## Flow 2 — Lead qualification

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted
    New --> Disqualified
    Contacted --> Qualified
    Contacted --> Disqualified
    Qualified --> Converted
    Converted --> [*]
    Disqualified --> [*]
```

Evidence: CRM PDF lifecycle sections, pp. 4-6.
Inference: explicit qualification prevents polluted projects and premature estimates.

Required fields before conversion:

- customer/contact identity;
- product category;
- responsible owner;
- next action;
- reason when disqualified;
- link to submitted configuration, if present.

## Flow 3 — Configuration to estimate

1. Manager/estimator opens project workspace.
2. Configuration draft is reviewed.
3. User edits only a draft copy; submitted versions remain immutable.
4. Estimator freezes a configuration version for pricing.
5. Estimate draft applies catalog/ruleset/markup references.
6. Estimate is frozen into `EstimateVersion`.

Evidence:

- Data spec §§4.1-4.5, 9, 12, 15-16 for schema validation, deterministic pipeline and snapshots.
- CRM PDF pp. 7-8 for estimate/quote workflow.

Requires Owner Approval:

- exact furniture type;
- pricing policy and rounding;
- who may freeze an estimate;
- whether estimate can be revised after quote sent.

## Flow 4 — Quote issue and follow-up

| Step | Proposed behavior | Source status |
| --- | --- | --- |
| Create quote draft from frozen estimate | Quote draft references one `EstimateVersion`. | Proposed Decision |
| Review customer-visible content | Internal cost/margin hidden. | Inference from confidentiality risk |
| Issue quote | Create immutable `QuoteVersion` and rendered PDF/document metadata. | Evidence + Inference |
| Record sent event | Channel, actor, time and document hash stored. | Proposed Decision |
| Create follow-up task | Task owns next action, not quote status itself. | Inference |
| Record customer response | Acceptance semantics require owner/legal approval. | Requires Owner Approval |

## Flow 5 — Not Now gates

The UI must not expose these as implementable MVP flows:

- production order release;
- BOM procurement;
- CNC output;
- official accounting posting;
- supplier purchase orders;
- automated manufacturing validation;
- AI-generated engineering dimensions.

If a stakeholder asks for one of these during MVP planning, the request should be recorded as a future context, not added to Slice 1 or Slice 2.
