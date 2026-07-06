# Product Brief

**Status:** Proposed — Requires Owner Approval
**Confidence:** Medium

## Product statement

Платформа помогает позаказному мебельному бизнесу сохранить непрерывный, проверяемый контекст от первого обращения клиента до коммерческого обязательства и, в следующих фазах, до инженерной и производственной спецификации.

Ядро продукта — не CRM-справочник и не универсальная ERP, а versioned workflow:

```text
customer intent
→ qualified demand
→ furniture project
→ reviewed configuration
→ costed estimate
→ customer-facing quote
→ future engineering baseline
```

## Problem

Текущая предметная область сочетает два разных класса данных:

- неструктурированные и изменчивые продажи: заявки, контакты, следующий шаг, переговоры;
- формальные версии коммерческих и инженерных документов, где скрытое изменение недопустимо.

Обычная CRM хорошо обслуживает первый класс, ERP/MRP — поздний производственный контур, но ни одна из исследованных систем не подтверждена как безопасная foundation для специфической цепочки configurator → estimate → quote → future engineering model. Это вывод архитектурного синтеза, а не доказательство невозможности любой интеграции.

## Users and jobs

| User | Primary job | MVP outcome |
| --- | --- | --- |
| Visitor/customer | Describe intent and request contact | Submission accepted once, reference returned |
| Manager | Qualify demand and keep next action visible | Lead converted without losing source context |
| Estimator/technologist | Turn a reviewed snapshot into priced work | Frozen estimate with explainable lines |
| Owner | Control pipeline, commitments and audit trail | Searchable timeline and immutable sent quote |
| Procurement/production | Use approved engineering baseline | Future; explicit integration boundary only |

## Product contours

### Public Website

Owns public content, presentation, analytics consent and submission UX. It emits `WebsiteSubmission` through a versioned API. It does not own CRM status or engineering data.

### CRM and Operations

Owns leads, customers, contacts, opportunities, furniture projects, tasks, activities and operational payment facts. It coordinates work but does not silently rewrite immutable versions.

### Furniture Configurator

Owns editable configuration drafts and emits immutable submitted versions. It represents customer intent and a preliminary price, not a manufacturing instruction.

### Engineering Core

Will own deterministic templates, rulesets, computed engineering specifications and validation. In MVP it is represented only by contracts/version metadata; production outputs are excluded.

### External systems

Official accounting, fiscal receipts and statutory reporting remain external. Future adapters exchange explicit documents/events; they do not share internal tables.

## Value proposition

- no lost context between website, manager and estimator;
- no silent recalculation of already sent commercial documents;
- one auditable next action per active lead/project;
- simple configurator value now without pretending it is production CAD;
- future path to BOM/procurement/CNC without importing their complexity into MVP.

## Success criteria for MVP

- duplicate public retries produce one submission/lead path;
- every active lead/project has an owner and next action or an explicit exception;
- a submitted configuration can be traced to one frozen estimate version and one sent quote version;
- sent quote bytes and commercial values do not change;
- all critical transitions produce audit events;
- one baseline furniture type completes the full workflow with deterministic preliminary calculations.

Quantitative business targets (conversion, response SLA, quote lead time, margin tolerance) are not present in sources and require owner input.

## Non-goals

- universal ERP or generic low-code platform;
- production planning, WMS, official accounting;
- arbitrary CAD modeling;
- automated manufacturing approval from customer input;
- choosing a framework before architecture and security decisions are approved.

## Evidence and confidence

- The internal [Project Data Model Specification](<../../Project Data Model Specification.txt>) strongly supports a strict parametric model, deterministic derivation and versioned JSON. It is authoritative for project intent, not external validation.
- The [CRM architecture research](<../../Архитектура_CRM_мебельного_бизнеса.pdf>) supports lifecycle separation, estimate/quote snapshots and accounting boundaries, but its product comparisons and delivery estimates have mixed source quality.
- The file [deep-research-report (1).md](<../../deep-research-report (1).md>) is a generic research guide, not product evidence.
