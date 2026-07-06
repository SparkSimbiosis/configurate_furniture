# ADR-005 — Versioning and immutability

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

The platform must preserve historical meaning: what the customer submitted, what the estimator priced, what quote was sent, and later what engineering/production artifacts were approved.

## Evidence

- `Project Data Model Specification.txt`, §§4.5 and 16, requires schema/engine/ruleset/catalog versions and snapshots.
- CRM PDF pp. 6-8 emphasizes historical estimates/quotes/documents.
- External invoice-builder repository documentation demonstrates the general snapshot pattern for historical invoice/quote exports.

## Proposed Decision

Use copy-on-write immutable versions for submitted, frozen, sent or approved artifacts. Corrections create new versions or superseding events; they do not silently mutate historical content.

## Rejected Alternatives

- **Mutable records plus audit log only:** rejected because downstream artifacts must reference exact inputs.
- **Full event sourcing now:** rejected as unnecessary complexity for MVP.

## Consequences

- Every version stores metadata: version number, source references, actor, time, schema/ruleset/catalog versions and hash.
- Drafts remain mutable; frozen/submitted/sent artifacts do not.
- Old quotes remain stable after template/catalog/ruleset updates.

## Owner approval required

- legal retention rules;
- correction/cancellation policy;
- customer approval evidence.
