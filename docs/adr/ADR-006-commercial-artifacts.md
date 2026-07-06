# ADR-006 — Estimate, quote and order evidence

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The sources discuss estimates and commercial offers, but legal commitment semantics depend on owner/legal decisions. The task specifically requires not confusing quote and order.

## Evidence

- CRM PDF pp. 7-8 describes estimates, quotations and documents.
- The task constraints require distinguishing Quote and Order and avoiding unsupported acceptance.
- Versioning evidence comes from `Project Data Model Specification.txt`, §16.

## Proposed Decision

Treat `EstimateVersion` as internal calculation evidence and `QuoteVersion` as customer-facing offer evidence. A future `OrderVersion` or contract approval event represents commercial commitment only after owner/legal approval defines it.

## Rejected Alternatives

- **One mutable quote/estimate object:** rejected because internal cost and customer offer have different visibility and lifecycle.
- **Quote equals order:** rejected because acceptance/legal commitment is not evidenced by the sources.

## Consequences

- Sent quote references one frozen estimate.
- Internal cost/margin is not copied into customer-visible artifacts.
- Order/contract workflow remains outside MVP unless owner approves semantics.

## Owner approval required

- jurisdiction, currency, tax and rounding;
- quote validity/expiration;
- acceptance evidence;
- payment terms and cancellation/correction semantics.
