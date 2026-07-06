# Information Architecture

**Status:** Proposed. Screen inventory is a product hypothesis, not an implementation backlog.

## Navigation model

```text
Public Website
  - Portfolio / product entry
  - Lead form
  - Simple configurator
  - Submission confirmation

Authenticated Core
  - Inbox
  - Leads
  - Customers
  - Opportunities
  - Furniture Projects
  - Configurations
  - Estimates
  - Quotes
  - Tasks
  - Documents
  - Catalog references
  - Settings / access policy

Not Now
  - BOM
  - Procurement
  - Production planning
  - CNC / nesting
  - Official accounting
```

## Core workspaces

| Workspace | Primary user | Evidence | Proposed purpose | Not Now |
| --- | --- | --- | --- | --- |
| Public intake | Visitor/customer | PDF p. 11; task scope | Capture contact, intent and optional configuration. | account portal, payments, production tracking |
| Lead inbox | Manager | PDF p. 11 | Triage new submissions, deduplicate, qualify, reject spam. | generic marketing automation |
| Project workspace | Manager/estimator | PDF p. 11; data spec §§5-6 | One place for opportunity, configuration versions, estimates, quotes, tasks and documents. | production dispatch |
| Configuration view | Customer/manager/estimator | data spec §§4-6, 11-12 | Show user inputs, selected template, version and non-production preview. | CAD/CAM editing |
| Estimate workspace | Estimator/owner | PDF pp. 7-8 | Internal cost, margin policy and frozen estimate versions. | official accounting ledger |
| Quote workspace | Manager/owner | PDF pp. 7-8 | Customer-facing offer, PDF/export and approval evidence. | tax filing or e-invoicing |
| Timeline | All internal roles, filtered by access | PDF p. 11 | Audit and operational context across events. | raw database audit viewer |

## Entity relationships visible to users

```mermaid
flowchart LR
    Submission["Website Submission"] --> Lead["Lead"]
    Lead -->|"qualified"| Opportunity["Opportunity"]
    Opportunity --> Project["Furniture Project"]
    Project --> Config["Configuration Versions"]
    Config --> Estimate["Estimate Versions"]
    Estimate --> Quote["Quote Versions"]
    Quote --> Task["Tasks / Follow-up"]
    Project --> Docs["Documents"]
    Project --> Timeline["Activity Timeline"]
```

## UX source-of-truth cues

| Artifact | UI must show | Reason |
| --- | --- | --- |
| Configuration draft | editable draft badge, schema version, template version | draft is not commercial evidence |
| Submitted configuration | immutable version, hash, source submission | estimate must reference exact input |
| Estimate draft | internal-only badge, cost visibility | not customer-facing |
| Frozen estimate | version, input references, actor/time | quote traceability |
| Sent quote | immutable offer version, PDF/hash, sent channel | legal/commercial audit |
| Payment fact | operational status and evidence reference | not statutory accounting |

## Open IA questions

1. Is the initial implementation single-company or multi-tenant?
2. Does the business need a customer portal in MVP, or only public intake?
3. Are estimator and manager separate roles in the first team?
4. Which language(s) should the public website and PDFs use?
5. What existing website/brand constraints must be preserved?
