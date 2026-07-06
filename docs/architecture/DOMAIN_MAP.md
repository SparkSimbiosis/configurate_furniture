# Domain Map

**Status:** Proposed

## Context map

```mermaid
flowchart TB
    Website["Website"] --> Intake["Lead Management"]
    Intake --> CRM["CRM Core / Customer Management"]
    CRM --> Projects["Furniture Projects"]
    Projects --> Config["Configurator"]
    Catalog["Catalog"] --> Config
    Config --> Estimation["Estimation"]
    Catalog --> Estimation
    Estimation --> Quotation["Quotation"]
    Quotation --> Documents["Documents"]
    Projects --> Tasks["Tasks & Notifications"]
    Quotation --> Orders["Order Management"]
    Orders --> Finance["Finance Light"]
    Config -.-> Engineering["Engineering Core (future)"]
    Catalog -.-> Engineering
    Engineering -.-> Procurement["Procurement (future)"]
    Engineering -.-> Production["Production (future)"]
    Procurement -.-> Production
```

Arrows show contract/event dependencies, not shared-table access.

## Context catalog

| Context | Purpose / main entities | Input → output | Source of truth | Relations | MVP |
| --- | --- | --- | --- | --- | --- |
| Website | public content and interaction | content/form → versioned submission | published content and client receipt | Lead Management, Configurator | Yes, intake only |
| Lead Management | safely ingest and qualify demand; `WebsiteSubmission`, `Lead`, `LeadSource` | submission → qualified/disqualified lead | lead record + audit trail | Website, CRM Core | Yes |
| CRM Core | sales relationship; `Opportunity` | qualified lead → opportunity outcome | opportunity state/versioned audit | Customer, Projects | Yes |
| Customer Management | party identity; `Customer`, `Contact`, `Address` | conversion/update → customer master | customer/contact master | CRM, Projects | Yes |
| Furniture Projects | workspace/coordination; `FurnitureProject` | opportunity/customer → project context | project aggregate | Configurator, Tasks, Documents | Yes |
| Configurator | customer intent; `ConfiguratorProject`, `ConfiguratorVersion` | parameters/catalog refs → submitted version/preview | immutable submitted configuration version | Projects, Catalog, Engineering | Yes, simple |
| Catalog | governed references; `Material`, `Hardware`, pricing/ruleset metadata | approved catalog change → catalog version | catalog/version owners | Configurator, Estimation, Engineering | Minimal |
| Estimation | internal calculation; `Estimate`, `EstimateVersion`, `EstimateLine` | configuration + catalog/policy → frozen estimate | frozen estimate version | Configurator, Catalog, Quotation | Yes |
| Quotation | customer offer; `Quote`, `QuoteVersion` | frozen estimate → issued offer | sent/approved quote version | Estimation, Documents, Orders | Yes |
| Order Management | confirmed commitment; `Order`, `OrderVersion` | accepted quote/contract → order | confirmed order version | Quotation, Finance, future Ops | Minimal/future |
| Documents | binary/version metadata; `Document`, `DocumentVersion` | render/upload → immutable file version | metadata + object hash | all contexts | Yes |
| Tasks & Notifications | work coordination; `Task`, `Reminder`, delivery record | domain fact/manual request → task/notification | task state; domain state remains elsewhere | Leads, Projects | Yes |
| Finance Light | operational plan/facts; `PaymentPlan`, `Payment` | order/manual confirmation → balance view | append-only payment facts | Orders, external accounting | Minimal |
| Engineering Core | deterministic production intent; engineering spec/rules | approved config + catalogs → computed model/BOM draft | approved engineering version + rules/catalog | Config, Catalog, Production | Future |
| Procurement | supply demand and actual purchase cost | approved BOM → requests/orders/receipts | procurement documents | Engineering, Finance, Production | Future |
| Production | work execution and manufacturing status | approved BOM/material readiness → work outputs | production order/execution events | Engineering, Procurement | Future |

## Ownership rules

- Entity names that sound similar do not imply shared ownership.
- A context may keep a local immutable reference/snapshot of another context's version, not edit that version.
- Cross-context denormalized read models are disposable and rebuildable.
- Domain events may update a consuming context only through its application service/invariants.

## Key anti-corruption boundaries

### Website → Lead Management

Validate and normalize external payloads while preserving original receipt/hash. Never allow the website to assign internal status or owner.

### Configurator → Estimation

Estimation consumes a submitted configuration version, not a mutable draft. Preliminary price is not silently promoted to an estimate.

### Quotation → Order

Approval evidence creates/confirms an order version; it does not mutate the sent quote.

### Core → Accounting

Map immutable commercial/payment facts to external identifiers. Reconciliation creates explicit correction/reconciliation events.

### Engineering → Production

Production consumes an approved engineering/BOM version. Customer configuration is never a direct work instruction.
