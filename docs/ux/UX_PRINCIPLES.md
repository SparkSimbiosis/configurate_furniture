# UX Principles

**Status:** Proposed — Requires Owner Approval for final role model and visual design.

## Evidence base

| Type | Source | What is supported |
| --- | --- | --- |
| Evidence | `Архитектура_CRM_мебельного_бизнеса.pdf`, p. 11 | Lead inbox, project workspace, timeline and version comparison are plausible screens for this domain. |
| Evidence | `Project Data Model Specification.txt`, §§4-6, 15-16 | Configuration, derived data and versions have different meanings and must not be visually collapsed. |
| Weak evidence | No user interviews, analytics, production process observation or current website source were supplied. | UX flow is a working hypothesis, not validated design. |

## Principles

1. **Workflow before entities.** The first experience should answer “what needs my attention now?” before exposing a generic object database.
2. **One object, many truths.** A furniture project has sales, configuration, commercial and future engineering truths. UI must show which truth is being edited or viewed.
3. **Versions are visible.** Submitted configurations, frozen estimates and sent quotes must display version, timestamp, actor and source references.
4. **Customer preview is not production proof.** MVP preview must be labeled as a visual/price aid, not a manufacturable engineering model.
5. **Cost and margin are privileged.** Internal cost, markup and margin must not appear in customer-facing screens or low-trust roles.
6. **Next action is explicit.** Every lead/project should have one visible owner and one next action, or be intentionally parked/closed.
7. **Audit over mystery automation.** State transitions should explain who changed what, when and from which version.
8. **Boring is good for operations.** MVP UI should optimize reliable qualification, quoting and follow-up before visual polish.

## Proposed UX constraints

- Use consistent terms: `Lead`, `Opportunity`, `Furniture Project`, `Configuration Version`, `Estimate Version`, `Quote Version`.
- Never let a user silently edit a submitted/sent artifact; edits create a new draft/version.
- Show stale references when a catalog/ruleset/configuration has a newer version, but do not mutate historical quotes.
- Keep production, procurement, CNC and accounting screens out of MVP navigation.
- Treat mobile public intake separately from authenticated internal operations.

## Requires Owner Approval

- final role names and access levels;
- whether managers may see internal cost/margin;
- customer approval evidence and legal wording;
- visual style and brand system;
- mobile requirements for managers/installers;
- language/localization requirements.
