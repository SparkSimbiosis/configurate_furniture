# Test Strategy

**Status:** Proposed. Test names are planning artifacts; no code or dependencies are introduced.

## Testing goals

1. Preserve source-of-truth boundaries.
2. Prove version immutability and traceability.
3. Keep public intake idempotent and safe.
4. Validate deterministic furniture calculations before generated outputs are trusted.
5. Prevent premature manufacturing/accounting scope from entering MVP.

## Evidence base

| Source | Supported test focus |
| --- | --- |
| `Project Data Model Specification.txt`, §§4, 9, 12, 15-16, 19, 22 | schema validation, deterministic pipeline, source-of-truth, snapshots, architectural prohibitions, acceptance criteria |
| CRM PDF pp. 4-11 | lead lifecycle, estimates/quotes, documents, tasks, UX workflow |
| CRM PDF pp. 13, 15-16 | security/auth/permission concerns |
| Current repository state | no implementation exists; tests are future gates |

## Future test layers

| Layer | What to test | Examples |
| --- | --- | --- |
| Schema/contract | API payloads and configuration JSON | required fields, units, version metadata, stable error shape |
| Domain unit | rules and transitions | valid/invalid lead transitions, copy-on-write versioning, money rounding policy |
| Golden fixtures | deterministic furniture calculation | same input + template/ruleset/catalog versions -> same computed result |
| Integration | module boundaries | submission creates lead safely; estimate references exact configuration version |
| Security | access control and public input | cost visibility, cross-project access, replay/idempotency, file URL access |
| UX acceptance | workflow completion | lead triage, quote issue, version comparison |
| Regression | immutable historical artifacts | old quote remains unchanged after catalog/template update |

## Minimum fixture set before implementation

- one named furniture type;
- one valid customer submission;
- one invalid/spam-like submission;
- one configuration draft;
- one submitted configuration version;
- one pricing/catalog fixture;
- one frozen estimate;
- one sent quote/PDF metadata record;
- at least one forbidden transition;
- at least one role that cannot see margin.

## Validation rules

- Do not test generated strings as proof of runtime behavior.
- Do not treat a PDF/text description as proof that a repository works for this product.
- Every deterministic calculation needs input, expected output, ruleset/catalog version and units.
- Every state transition test needs actor, previous state, command, resulting state and audit event.
- Every immutable artifact test needs old hash/reference and attempted mutation behavior.

## Not Now

- end-to-end browser automation;
- load tests;
- CNC output verification;
- production scheduling tests;
- statutory accounting tests;
- paid service integration tests.
