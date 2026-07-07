# Decision Matrix

**Status:** Reference index updated with owner decisions captured on 2026-07-07. Authoritative planning sources are [OWNER_DECISIONS_ACCEPTED](OWNER_DECISIONS_ACCEPTED.md) and [ARCHITECTURE_BASELINE](ARCHITECTURE_BASELINE.md).

| Decision | Recommendation | Alternatives | Blocks Slice 1 | Evidence Confidence | Owner Status |
| --- | --- | --- | ---: | --- | --- |
| D-01 Product boundaries | One platform with explicit modules | Separate products integrated later | YES | Medium/High | Accepted |
| D-02 Foundation strategy | Focused custom core; references/integrations later | CRM fork; ERP-first | YES | Medium | Accepted |
| D-03 Architecture style | Modular monolith first | Microservices now | YES | High | Accepted |
| D-04 Persistence strategy | Hybrid logical model: relational workflow + validated config versions | relational-only; JSON-heavy | YES | High for logical model | Accepted |
| D-05 Configurator source of truth | Versioned Configuration Model; production docs derived | production-ready configurator now | NO for Slice 1; YES for Slice 2 | High | Accepted |
| D-06 Versioning and snapshots | Immutable snapshots for significant versions | mutable records + audit only | PARTIAL | High | Accepted |
| D-07 Estimate and quote immutability | Approved artifacts immutable; changes create revisions | mutable quote until order | NO for Slice 1; YES for Slice 2 | Medium/High | Accepted |
| D-08 File storage boundary | Abstract storage interface; local MVP storage, adapters later | database blobs by default | NO | High for boundary | Accepted |
| D-09 Accounting boundary | Official accounting out of core | accounting-lite in MVP | NO | Medium/High | Accepted |
| D-10 Auth and permissions | Owner + Manager; RBAC later | owner-only; full RBAC | YES | High for need, low for mechanism | Accepted |
| MVP furniture type | Wardrobes / custom cabinets | base cabinet; generic rectangular carcass | NO for Slice 1; YES for Slice 2 | Medium | Accepted |
| Visualization | Simple previews only | 2D SVG only; simple 3D | NO | Medium | Accepted |
| Preliminary pricing | Approximate pricing only | exact formula; disabled pricing | NO for Slice 1; YES for Slice 2 | Medium/Low | Accepted |
| Customer save flow | No customer account; manager saves project | anonymous session; magic link; account | NO | Medium/Low | Accepted |
| Currency/jurisdiction | Single jurisdiction | multi-currency/tax; official accounting | NO unless money enters Slice 1 | Low/Medium | Accepted |
| Slice 1 | Website Adapter -> Canonical Submission -> Lead Intake -> CRM/project/timeline/tasks | configurator-first slice | YES | Medium/High | Approved |
| Current website integration | Website Adapter hides internal model | direct website write to internal model | YES | Medium | Accepted |
| Event principle | Immutable business events; current state derived from event history | mutable state only | YES | Owner directive | Accepted |
