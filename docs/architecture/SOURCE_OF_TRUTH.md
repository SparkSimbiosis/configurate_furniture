# Source of Truth

**Status:** Proposed

## Rules

1. “Source of truth” means the authoritative record for a specific decision, not one universal database object.
2. Mutable aggregates and immutable content versions are separate.
3. Derived output stores provenance and can be regenerated where promised.
4. Issued/approved artifacts are corrected by supersession or compensating facts, never hidden overwrite.

## Authority matrix

| Area | Source of truth | Mutable / immutable | Versioning |
| --- | --- | --- | --- |
| Website submission | accepted `WebsiteSubmission` receipt: normalized envelope + request hash + permitted raw payload | Immutable after acceptance; processing state mutable separately | contract version; duplicate retries reference same receipt |
| Lead | `Lead` aggregate and audited transitions | Mutable until terminal; terminal history immutable | optimistic revision + audit events, not content versions |
| Customer | `Customer`/`Contact` master | Mutable with audited corrections | revision/audit; legal identity snapshots in issued docs |
| Opportunity | `Opportunity` aggregate | Mutable until won/lost | revision/audit |
| Furniture project | `FurnitureProject` aggregate | Mutable metadata/status | revision/audit; references immutable artifacts |
| Client configuration | `ConfiguratorProject` draft | Mutable draft | draft revision |
| Submitted configuration | `ConfiguratorVersion` content | Immutable | explicit version chain and hash |
| Approved configuration | approved `ConfiguratorVersion` or future `EngineeringSpecificationVersion` depending approval meaning | Immutable | approval event + supersession |
| Estimate | current draft under `Estimate` | Mutable before freeze | draft revision |
| Frozen estimate | `EstimateVersion` | Immutable | version chain, content hash, catalog/policy snapshots |
| Quote | `QuoteVersion` | Draft mutable; Sent/Approved/Rejected/Expired immutable | new version for change; rendered document hash |
| Order | `Order` status + confirmed `OrderVersion` | status mutable; confirmed commercial content immutable | version/supersession/change order |
| Draft BOM | future engineering working draft | Mutable | draft revision |
| Approved BOM | `BOMVersion` approved for a named purpose | Immutable operational baseline; derived with provenance | version chain + engineering/rules/catalog references |
| Supplier price | governed catalog price record | Mutable effective-dated catalog | catalog version/effective dates; copied into estimates/orders |
| Payment plan | plan version tied to order | change through new version | explicit version/reason |
| Payment | append-only confirmed/corrected payment fact | Immutable fact; reversals/refunds are new facts | external reference + idempotency + correction link |
| Document | `DocumentVersion` metadata plus stored object bytes/hash | bytes immutable; descriptive container metadata mutable | new file version; supersession |

## Required distinctions

```text
Lead ≠ Customer
Opportunity ≠ FurnitureProject
FurnitureProject ≠ Order
Customer Configuration ≠ Engineering Specification
EstimateVersion ≠ QuoteVersion
QuoteVersion ≠ OrderVersion
Draft BOM ≠ Approved BOMVersion
Planned Cost ≠ Actual Cost
Operational Finance ≠ Official Accounting
```

### Why they differ

- A lead may be spam; a customer is a recognized party.
- An opportunity measures a sales outcome; a furniture project coordinates work.
- A project can contain multiple proposals/orders/change orders.
- Customer intent can be incomplete or unmanufacturable.
- Estimate exposes internal cost logic; quote exposes an offer.
- A quote can expire/reject; an order records accepted commitment.
- Draft BOM is working engineering output; approved BOM is a frozen operational baseline.
- Planned cost is a snapshot/forecast; actual cost comes from receipts/work facts.
- Operational finance supports decisions; official accounting satisfies statutory requirements elsewhere.

## Configuration truth hierarchy

```text
TemplateVersion + CatalogVersion + RulesetVersion
                     +
             ConfigurationVersion
                     +
          approved explicit overrides
                     ↓
       ComputedEngineeringModel (derived)
                     ↓
      BOM / Drawings / Preview / CNC (derived)
```

For MVP, only the top configuration and simple preview/preliminary pricing are implemented. A preview is never manufacturing evidence.

## Commercial truth hierarchy

```text
ConfigurationVersion
→ EstimateVersion (internal)
→ QuoteVersion (offer)
→ approval evidence
→ OrderVersion / contract (commitment)
→ PaymentPlanVersion
→ Payment facts
```

## Corrections

- Wrong mutable master data: audited correction.
- Wrong issued content: new superseding version, never edit bytes.
- Wrong payment: reversal/refund/correction fact.
- Duplicate submission: link replay to original receipt.
- External-system mismatch: reconciliation issue/event; no silent overwrite.

## Time, identity and money

- IDs are stable opaque identifiers and not display names.
- Times are UTC instants with source timezone where business meaning requires it.
- Money is integer minor units plus ISO currency and explicit rounding policy.
- Effective-dated catalog values are captured into immutable downstream versions.
