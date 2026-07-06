# Architecture Options

**Status:** Proposed
**Decision owner:** Николай

## Evaluation scale

`5` is most favorable for the project. For risk criteria, `5` means low risk. Scores are directional because no proof-of-concept, team profile or total-cost model was supplied.

## Options

### A — ERP-first

ERPNext/Odoo/Dolibarr plus a separate configurator and integration layer.

### B — CRM-first

Twenty/EspoCRM/Frappe CRM plus custom estimation, configuration and later production modules.

### C — Custom modular monolith

Own backend/domain model and UI, with selected libraries rather than a product fork.

### D — Hybrid custom core

Custom modular-monolith CRM/configurator/commercial core, external official accounting, and optional future ERP/specialist integrations behind adapters.

Option D uses Option C as its internal implementation style. The distinction is product ownership: D explicitly refuses to absorb statutory accounting and leaves a supported external-system boundary.

## Comparison

| Criterion | A ERP-first | B CRM-first | C Custom | D Hybrid |
| --- | ---: | ---: | ---: | ---: |
| Launch speed | 3 | 3 | 2 | 3 |
| Furniture workflow fit | 3 | 2 | 5 | 5 |
| Configurator integration | 2 | 3 | 5 | 5 |
| Customization complexity | 2 | 2 | 3 | 4 |
| Maintenance cost | 2 | 2 | 3 | 4 |
| UX control | 2 | 3 | 5 | 5 |
| BOM/procurement now | 5 | 1 | 1 | 2 |
| Versioning fit | 3 | 2 | 5 | 5 |
| API/extensibility | 3 | 4 | 5 | 5 |
| Low vendor lock-in | 2 | 2 | 5 | 4 |
| Low dead-end risk | 3 | 2 | 4 | 5 |
| MVP suitability | 2 | 3 | 4 | 5 |
| Future CAM suitability | 2 | 2 | 5 | 5 |
| **Directional total / 65** | **34** | **31** | **47** | **57** |

## Option analysis

### A — ERP-first

**Strengths:** existing BOM, procurement, inventory, manufacturing and accounting concepts; mature operational controls.

**Weaknesses:** early scope and UX are dictated by ERP data models; customer configuration and engineering provenance still require custom modules; upgrade-safe customization is a major workstream.

**Evidence:** ERPNext officially exposes manufacturing/order capabilities; Odoo Community licensing is documented. No project-specific integration prototype or cost model exists.

**Fit:** reserve option, not recommended foundation.

### B — CRM-first

**Strengths:** commodity lead/contact/pipeline UX and permissions arrive sooner.

**Weaknesses:** configuration/estimate/BOM still need a separate domain core; copyleft/commercial license boundaries vary; two overlapping extension models may increase coupling.

**Evidence:** Twenty and EspoCRM are active and extensible, but their repositories do not prove furniture workflow fit.

**Fit:** useful reference; not recommended foundation.

### C — Custom modular monolith

**Strengths:** clean ownership, exact version semantics, full configurator integration and future engineering fit.

**Weaknesses:** team must build commodity CRM/auth/admin features and maintain them.

**Evidence:** strongest alignment with the internal data specification and the PDF's final recommendation, though delivery effort is unquantified.

**Fit:** technical foundation of the recommended option.

### D — Hybrid custom core

**Strengths:** retains custom domain control while avoiding statutory-accounting and future specialist reinvention; allows ERP integration when business evidence demands it.

**Weaknesses:** requires disciplined adapter contracts and source-of-truth governance; integration is not free.

**Evidence:** both domain sources insist on separating configuration/engineering from CRM and official accounting.

**Fit:** recommended.

## Recommendation

Choose **Option D: Hybrid custom core**, implemented initially as one custom modular monolith with one transactional database. Do not fork a CRM/ERP. Keep official accounting external and reserve stable integration seams for later ERP/MRP, file storage and payment/fiscal services.

This is `Proposed`, not owner-accepted.

## Reserve option

Use **ERPNext as an external operations system**, not as the configurator/CRM codebase, if all of these become true:

- production/MRP must ship before custom engineering workflows;
- the business accepts ERPNext process and data-model constraints;
- a proof-of-concept maps configuration/estimate/order/BOM identifiers without duplicate truths;
- GPL, operations and upgrade implications receive legal/technical approval.

## Revisit triggers

- production/procurement becomes the dominant near-term value;
- team capacity cannot support custom commodity CRM/security features;
- a candidate passes a scored proof-of-concept with lower five-year cost;
- regulatory/accounting integration requires a different system boundary;
- measured scale or organizational autonomy invalidates one-deployable architecture.
