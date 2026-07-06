# ADR Index

**Status:** Proposed ADR set. None of these decisions is owner-accepted yet.

## Status taxonomy

- `Proposed Decision`: recommended by this Foundation Pack.
- `Requires Owner Approval`: cannot be implemented without explicit owner disposition.
- `Accepted Decision`: none in this ADR set.
- `Rejected Alternative`: alternative ruled out by current evidence for MVP/foundation, still revisitable when assumptions change.

## ADRs

| ADR | Title | Status | Owner gate |
| --- | --- | --- | --- |
| [ADR-001](ADR-001-product-boundaries.md) | Product boundaries and foundation strategy | Proposed | yes |
| [ADR-002](ADR-002-modular-monolith.md) | Modular monolith before services | Proposed | yes |
| [ADR-003](ADR-003-data-storage-strategy.md) | Relational state plus schema-validated JSONB versions | Proposed | yes |
| [ADR-004](ADR-004-configuration-engineering-boundary.md) | Customer configuration is not engineering specification | Proposed | yes |
| [ADR-005](ADR-005-versioning-immutability.md) | Versioning and immutability | Proposed | yes |
| [ADR-006](ADR-006-commercial-artifacts.md) | Estimate, quote and order evidence | Proposed | yes |
| [ADR-007](ADR-007-mvp-boundary.md) | MVP boundary and Not Now | Proposed | yes |
| [ADR-008](ADR-008-documents-files-boundary.md) | Documents and file storage boundary | Proposed | yes |
| [ADR-009](ADR-009-external-accounting-boundary.md) | External accounting boundary | Proposed | yes |
| [ADR-010](ADR-010-security-auth-permissions.md) | Security baseline; auth and permissions deferred | Proposed | yes |

## Review instruction for owner

For each ADR, choose one disposition:

- accept as written;
- accept with modification;
- reject and name the replacement;
- defer with named missing evidence.

No implementation should begin until the ADRs relevant to that slice are dispositioned.
