# Data Contracts

**Status:** Proposed conceptual contracts; not final API/schema.

## Contract principles

- contracts are versioned independently from internal tables;
- strict validation rejects unknown/invalid security-critical fields;
- IDs are opaque strings; units, currency and time are explicit;
- public/external contracts carry correlation and idempotency metadata;
- sensitive content is minimized;
- backward-compatible additions are preferred; breaking changes require a new major contract version;
- consumers never infer “latest” for immutable business artifacts.

## Common envelope

```json
{
  "contractVersion": "1.0.0",
  "messageId": "opaque-id",
  "occurredAt": "UTC-instant",
  "correlationId": "opaque-id",
  "data": {}
}
```

Events also identify actor/service and causation. Public requests identify idempotency outside or inside the envelope according to the API convention.

## Scalar conventions

| Type | Convention |
| --- | --- |
| Dimension | integer millimetres |
| Money | integer minor units + ISO 4217 currency |
| Time | RFC 3339 UTC instant; business timezone explicit when relevant |
| ID | stable opaque identifier |
| Version | explicit version ID plus schema/template/rules/catalog versions |
| Hash | algorithm-prefixed lowercase representation, e.g. `sha256:…` |
| Enum | closed set per major contract; unknown values fail safely |

## Lead submission

```json
{
  "contractVersion": "1.0.0",
  "idempotencyKey": "caller-or-server-key",
  "submittedAt": "UTC-instant",
  "source": {
    "channel": "website",
    "campaign": "optional-minimized-metadata"
  },
  "contact": {
    "name": "text",
    "phone": "optional",
    "email": "optional"
  },
  "request": {
    "message": "bounded-text",
    "configurationVersionId": "optional"
  },
  "privacy": {
    "noticeVersion": "version",
    "consentCapturedAt": "UTC-instant"
  }
}
```

At least one approved contact method is required. Exact consent/legal fields require owner/legal review. Server stores request hash and returns the original receipt on an identical replay.

## Submitted configuration

```json
{
  "schemaVersion": "1.0.0",
  "versionId": "opaque-id",
  "projectId": "opaque-id",
  "units": "mm",
  "template": {
    "id": "base-item",
    "version": "1.0.0"
  },
  "catalogVersion": "opaque-version",
  "rulesetVersion": "opaque-version",
  "parameters": {},
  "componentSelections": [],
  "overrides": {},
  "preliminaryPricing": {
    "currency": "ISO-code",
    "amountMinor": 0,
    "assumptionVersion": "opaque-version"
  },
  "contentHash": "sha256:…"
}
```

The content never includes UI transient state, binary preview data, CRM status or generated CNC.

## Estimate version

Conceptually includes exact configuration version, line snapshots, internal cost, markup, customer price, currency/rounding, tax assumptions, totals, catalog/policy provenance, validation and hash. Cost visibility is authorization-sensitive.

## Quote version

Conceptually includes:

- quote/version and customer/project IDs;
- source estimate version;
- customer/business identity snapshots;
- grouped customer-visible lines;
- currency, totals, validity and terms;
- approval/issue metadata;
- generated document version/hash.

It excludes internal cost/margin unless an explicitly authorized internal projection is requested.

## Audit event

```json
{
  "eventId": "opaque-id",
  "eventType": "quote.sent",
  "occurredAt": "UTC-instant",
  "actor": {
    "type": "user-or-service",
    "id": "opaque-id"
  },
  "subject": {
    "type": "QuoteVersion",
    "id": "opaque-id"
  },
  "fromState": "draft",
  "toState": "sent",
  "reasonCode": "issued-to-customer",
  "correlationId": "opaque-id",
  "metadata": {
    "documentVersionId": "opaque-id"
  }
}
```

Audit metadata must not copy secrets, full PII payloads or file contents.

## Errors

Errors expose stable machine code, safe message, correlation ID and field paths. They do not expose stack traces, secrets, SQL or authorization-sensitive existence.

```json
{
  "error": {
    "code": "IDEMPOTENCY_KEY_REUSED_WITH_DIFFERENT_REQUEST",
    "message": "Request conflicts with the original idempotent request.",
    "correlationId": "opaque-id"
  }
}
```

## Contract governance

- owner per contract;
- JSON Schema/OpenAPI or equivalent machine-readable specification during implementation planning;
- examples and negative fixtures;
- compatibility tests for producer/consumer;
- deprecation window and observed consumer inventory;
- no application implementation is authorized by this document.
