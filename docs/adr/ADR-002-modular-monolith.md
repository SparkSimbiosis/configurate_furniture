# ADR-002 — Modular monolith before services

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

MVP workflows require consistent changes across submission, lead, customer/project, configuration, estimate, quote and audit records. There is no source evidence for independent scale, release cadence or team ownership that would justify microservices.

## Evidence

- CRM PDF pp. 10-12 recommends a modular backend and includes local transactional workflow concerns.
- The task principles require modular monolith first and explicit context boundaries.
- `Project Data Model Specification.txt`, §§12 and 15, expects deterministic pipelines and traceable inputs/outputs.

## Proposed Decision

Use one deployable modular monolith with explicit bounded contexts, application services/contracts and post-commit events for reactions.

## Rejected Alternatives

- **Microservices now:** rejected due to transaction and delivery complexity without scale evidence.
- **Single unstructured monolith:** rejected because CRM, configuration, estimation and future production have different ownership and truth semantics.

## Consequences

- MVP can use one transaction manager for key invariants.
- Modules must avoid importing each other's persistence internals.
- Service extraction is a future evidence-based refactor, not a starting premise.

## Owner approval required

- final framework/runtime stack;
- deployment shape;
- team constraints that could change modularity decisions.
