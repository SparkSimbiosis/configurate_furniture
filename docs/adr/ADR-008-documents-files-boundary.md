# ADR-008 — Documents and file storage boundary

**Status:** Proposed Decision — Requires Owner Approval
**Date:** 2026-07-07

## Context

Quotes, attachments and future drawings/CNC files need metadata, access policy and immutable references. The data specification explicitly avoids embedding binary files in the main configuration JSON.

## Evidence

- `Project Data Model Specification.txt`, §14, says files should live in file/object storage while JSON stores references and metadata.
- CRM PDF p. 8 covers document and file handling in the CRM workflow.
- Security baseline identifies generated PDFs/attachments as protected data.

## Proposed Decision

Store file/document metadata, version, hash and access policy in the core database. Store bytes behind a storage abstraction. Do not choose a provider in the Foundation Pack.

## Rejected Alternatives

- **Database blobs by default:** rejected because the source points to file/object storage and metadata separation.
- **Public static files:** rejected because documents may contain PII/commercial evidence.
- **Provider-specific design now:** rejected because hosting/storage target is owner-dependent.

## Consequences

- Documents are referenced by immutable IDs and content hashes.
- Access checks are required before download.
- Object lifecycle/retention and malware scanning must be designed before implementation.

## Owner approval required

- storage target/provider;
- retention/deletion policy;
- malware scanning approach;
- document template/legal wording.
