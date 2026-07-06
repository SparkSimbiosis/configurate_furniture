# Source Register

**Status:** Evidence inventory for Foundation Pack. Prompts and instructions are not research evidence.

## Baseline sources

| ID | Source file | Type | Use in Foundation Pack | Confidence |
| --- | --- | --- | --- | --- |
| SRC-001 | `Project Data Model Specification.txt` | Internal architecture/specification source | Configurator, source-of-truth, validation, versioning, deterministic pipeline, JSONB/storage boundaries | HIGH for owner intent; MEDIUM until validated with real furniture fixture |
| SRC-002 | `Архитектура_CRM_мебельного_бизнеса.pdf` | Research/report source | CRM workflow, domain map, MVP staging, open-source candidates, estimate/quote/document/task concepts, security concerns | MEDIUM for domain framing; LOW/MEDIUM for product ranking and schedule |
| SRC-003 | `deep-research-report (1).md` | Generic research-method guide | Method reminders only | LOW as project/domain evidence |

## Non-evidence inputs

| Input | Why not evidence |
| --- | --- |
| Foundation synthesis prompt | It is the requested work plan and output contract, not an independent research result. |
| Chat instructions / owner constraints | They define permissions and acceptance gates, not domain facts. |
| Generated Foundation Pack documents | They are synthesis outputs; they must point back to baseline sources or marked inference. |

## External verification notes

Targeted external primary-source checks were used only to reduce risk around high-impact open-source claims. They do not convert any third-party repository into an approved foundation or dependency.

Checked categories:

- CRM/ERP repositories and license pages referenced by the PDF;
- configurator/invoice repositories referenced as potential inspiration;
- official project pages where available.

No external source check included:

- security audit;
- dependency review;
- runtime test;
- integration proof-of-concept;
- legal advice.

## Source quality issues

- The task brief implied more research material than the repository actually contained.
- No current website source, analytics, user interviews, process observation or sample production projects were supplied.
- The PDF mixes primary sources, vendor pages and secondary comparisons.
- The data specification is strong as intent but not externally validated.
- The generic deep-research report is not domain-specific and has no exact citations.
