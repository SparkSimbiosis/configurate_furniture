# Status Models

**Status:** Proposed — transition permissions require owner approval.

## Common rules

- Each lifecycle has its own typed status; no universal `status`.
- Transition commands validate actor, current state, required data and idempotency.
- Terminal/issued states are not “reopened”; create a new version/process where appropriate.
- Every transition records `from`, `to`, actor/service, time, reason, correlation and relevant version IDs.
- “Viewed”, “emailed” and similar observations are events unless they change business authority.

## 1. Lead

**States:** `new`, `assigned`, `contacting`, `qualified`, `disqualified`, `converted`.

| Transition | Actor | Conditions | Side effects / audit |
| --- | --- | --- | --- |
| new → assigned | owner/router | active user | owner, next-action task |
| assigned → contacting | manager | owner assigned | contact attempt activity |
| new/assigned/contacting → qualified | manager | contact and qualification fields | enable conversion |
| new/assigned/contacting → disqualified | manager | reason code | close open lead tasks |
| qualified → converted | manager | atomic customer/opportunity/project conversion | terminal conversion links |

`converted` and `disqualified` are terminal. Re-engagement creates a new lead linked to the customer/history.

## 2. Opportunity

**States:** `discovery`, `measurement`, `estimating`, `proposal`, `negotiation`, `won`, `lost`.

Allowed forward/back transitions reflect real sales iteration: `proposal ↔ negotiation`, `negotiation → estimating` with reason. Manager triggers; `won` requires approval/order evidence policy, `lost` requires reason. Every transition is audited. Opportunity status never changes project execution status.

## 3. Furniture Project

**States:** `draft`, `active`, `on_hold`, `completed`, `cancelled`.

- conversion creates `draft`;
- manager activates after ownership/site/basic scope;
- manager/owner may hold with reason;
- completion requires no blocking active work under the MVP policy;
- cancellation requires reason and does not delete artifacts.

Project status is coordination state, not sales, order or production state.

## 4. Configuration

**States:** `draft`, `submitted`, `under_review`, `approved`, `rejected`, `superseded`.

- customer/manager edits only `draft`;
- submit validates schema and creates immutable version;
- estimator moves submitted → under_review;
- authorized estimator approves/rejects with reason;
- new submitted version may supersede a prior non-current version.

Approval in MVP means “approved for estimation”, not “production approved”. A future engineering status model must name its approval purpose.

## 5. Estimate

**States:** `draft`, `frozen`, `superseded`, `cancelled`.

- estimator edits draft;
- freeze requires valid lines, currency, rounding, configuration version, captured price inputs and authorization;
- frozen is immutable;
- new frozen version supersedes the old only through explicit linkage;
- cancellation records reason and does not delete versions.

## 6. Quote

**States:** `draft`, `sent`, `approved`, `rejected`, `expired`, `superseded`, `cancelled`.

- draft → sent requires frozen estimate, rendered document/hash and send actor;
- sent → approved requires owner-approved evidence policy;
- sent → rejected/expired records evidence/reason;
- sent/approved content is immutable;
- commercial change creates a new draft/version and may supersede an earlier version;
- “viewed” is an event, not a status.

## 7. Order

**States:** `draft`, `confirmed`, `in_progress`, `fulfilled`, `cancelled`.

Order Management is mostly future. Confirmation requires accepted quote/contract evidence and immutable content version. Change after confirmation uses a new order/change-order version. Cancellation after work/payment requires an explicit compensation policy.

## 8. Payment

Actual payment fact states: `pending`, `confirmed`, `failed`, `reversed`, `refunded`.

- external/manual confirmation must be idempotent and authorized;
- confirmed is never edited to failed;
- reversal/refund is a linked new fact/transition with amount and reference;
- manual confirmation requires evidence and enhanced audit.

Payment-plan line states are separate: `planned`, `due`, `partially_paid`, `paid`, `overdue`, `waived`.

## 9. Document

**States:** `draft`, `generated`, `issued`, `superseded`, `voided`.

- generated requires bytes, MIME, size and hash;
- issued binds business version and delivery evidence;
- issued bytes are immutable;
- corrected content is a new version;
- voiding requires reason/authority and preserves access for audit policy.

Uploaded supporting files may use `uploaded`, `quarantined`, `available`, `rejected`, `deleted_by_retention`, separate from issued-document lifecycle.

## 10. Production — future

**States:** `planned`, `blocked`, `released`, `in_progress`, `quality_check`, `ready`, `completed`, `cancelled`.

Release requires approved engineering/BOM version, material/readiness policy and authorization. Production transitions are deliberately not implemented in MVP; the list prevents reuse of project status for shop-floor execution.

## Transition ownership matrix

| Lifecycle | Primary actor | Higher-risk overrides |
| --- | --- | --- |
| Lead/Opportunity | Manager | Owner/sales lead |
| Project | Manager | Owner |
| Configuration | Customer/Manager draft; Estimator review | Senior technologist for engineering approval |
| Estimate | Estimator | Owner for policy override |
| Quote | Manager/Owner | Owner for cancellation/void |
| Order/Payment | Owner/finance role | dual-control policy to decide |
| Document | originating module | owner/compliance for void |
| Production | future production role | technologist/production lead |

Exact role names and record scope are `Requires Owner Approval`.
