# ADR-004 — Customer configuration is not engineering specification

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The task requires a simple MVP configurator, while the data specification also describes future engineering outputs such as parts, operations, BOM, drawings, nesting and CNC. Treating a customer-facing configuration as production-ready would overstate the evidence and create manufacturing risk.

## Evidence

- `Project Data Model Specification.txt`, §§5.1-5.3, separates customer configuration, computed engineering model and production outputs.
- `Project Data Model Specification.txt`, §9, separates schema, domain and manufacturing validation.
- `Project Data Model Specification.txt`, §19, prohibits AI-generated final production dimensions and CNC files before manufacturing validation.
- CRM PDF pp. 7-8 places BOM/procurement beyond sales quoting concerns.

## Proposed Decision

MVP configuration is a customer/sales artifact. Engineering specification, production BOM, CNC/nesting and manufacturing validation are future contexts. A submitted configuration may feed an estimate, but it cannot authorize production.

## Rejected Alternatives

- **Production-ready MVP configurator:** rejected as under-evidenced and unsafe.
- **No configurator in MVP:** rejected because the task scope asks for one simple configurable item.

## Consequences

- MVP preview and price must be labeled preliminary.
- Future engineering approval creates a new version chain.
- Production/CNC scope remains blocked until deterministic fixtures and owner approval exist.

## Owner approval required

- MVP furniture type;
- depth of configurator;
- manufacturing review workflow;
- whether production/CNC should be accelerated.
