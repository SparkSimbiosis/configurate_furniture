# Security Baseline

**Status:** Proposed — auth/session strategy, role matrix and hosting are Requires Owner Approval.

## Scope

This document sets minimum security expectations for future implementation. It does not choose a framework, identity provider, session mechanism, cloud provider or paid service.

## Evidence and inference

| Type | Source | Fact | Security interpretation |
| --- | --- | --- | --- |
| Evidence | CRM PDF pp. 13, 15-16 | The platform includes internal CRM records, roles and authentication considerations. | Access control is a first-class domain concern. |
| Evidence | Data spec §§4-6, 15-16 | Configuration, derived outputs and historical versions must retain meaning over time. | Integrity and immutability matter as much as confidentiality. |
| Evidence | CRM PDF pp. 7-10 | Estimates, quotes, payments, documents and tasks are in scope. | PII, commercial data and operational evidence need different policies. |
| Inference | No current implementation or threat model supplied. | Mechanism selection is premature. | Use baseline controls now; defer final auth/session decision. |

## Trust zones

| Zone | Examples | Baseline controls |
| --- | --- | --- |
| Public unauthenticated | Website forms, configurator submission | validation, spam/rate controls, idempotency, consent capture, no internal data exposure |
| Authenticated internal | CRM, estimates, quotes, tasks | session protection, authorization checks in services, audit events |
| Privileged internal | cost/margin, settings, access policy, catalog governance | explicit role/permission approval, stronger audit, least privilege |
| File/document access | uploads, quote PDFs, attachments | malware scanning plan, immutable object identity, expiring access, metadata access checks |
| External systems | future accounting, email, storage, ERP | adapter boundary, signed/replay-safe callbacks, no hidden write paths |

## Data classification

| Class | Examples | Required handling |
| --- | --- | --- |
| Public | portfolio content, generic product descriptions | editable only by authorized staff |
| Personal data | customer name, phone, email, address, comments | access-scoped, retention policy required, no unnecessary copying to events/logs |
| Commercial confidential | internal cost, margin, markup rules, supplier prices | role-restricted; never customer-visible by accident |
| Immutable evidence | submitted config, frozen estimate, sent quote, approval event | append/supersede; never silent mutation |
| Secrets | API keys, auth config, tokens, connection strings | not stored in docs, prompts, git or evidence pack |

## Required implementation controls

- Validate all public submissions server-side.
- Use idempotency for public form/configurator submission.
- Do not trust client-computed price, dimensions or permissions.
- Enforce authorization in application services and data access, not only UI.
- Record actor, time, correlation ID and version references for critical transitions.
- Do not copy full sensitive payloads into domain events when an ID/reference is enough.
- Prevent horizontal access between customers/projects if multi-tenancy is later selected.
- Treat generated PDF/object access as protected data, not public static files.
- Keep audit logs tamper-evident enough for operational review.

## Requires Owner Approval before implementation

- single-company vs multi-tenant model;
- final auth/session strategy;
- password, MFA and recovery policy;
- role names and permission matrix;
- cost/margin visibility;
- retention/deletion policy for personal data;
- file storage provider and malware scanning approach;
- jurisdiction-specific privacy/commercial requirements.

## Explicit non-decisions

- No JWT-cookie strategy is accepted.
- No external identity provider is selected.
- No paid service is approved.
- No database, deployment or infrastructure change is authorized by this document.
