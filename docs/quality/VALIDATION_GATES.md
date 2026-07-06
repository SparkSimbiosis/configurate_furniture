# Validation Gates

**Status:** Proposed operational checklist for this documentation branch and future tasks.

## Documentation branch gates

Run before the feature commit:

| Gate | Command/check | Expected result |
| --- | --- | --- |
| Git whitespace | `git diff --check` | no whitespace errors |
| Dirty scope | `git status --short --branch` | only intended docs before commit; clean after commit |
| Secrets scan | keyword scan for tokens/keys/passwords | no secret values |
| Local path scan | absolute path scan | no local paths except explicitly documented operational notes |
| Empty files | file length check | no zero-byte docs |
| Internal links | Markdown link target check | all local links resolve |
| Mermaid fences | fence balance/check | mermaid blocks are closed |
| Status taxonomy | grep for `Accepted` | no accidental accepted architecture decisions |
| Duplicate docs | heading/content review | no empty/template/duplicate documents |
| Verifier | independent report | CRITICAL/HIGH resolved or owner-blocked |

## Future implementation gates

| Stage | Required evidence |
| --- | --- |
| Before code | owner-dispositioned ADRs, selected Slice 1, frozen contracts |
| Before DB migration | explicit owner approval with target database and rollback plan |
| Before auth implementation | approved threat model, session/auth mechanism and role matrix |
| Before external integration | adapter contract, credentials policy, sandbox/test target and owner approval |
| Before production/CNC | deterministic fixtures, engineering validation and owner approval |
| Before merge to main | PRE-MERGE gate with clean verdict |

## Evidence rules

- A prompt is an instruction, not research evidence.
- A repository README is evidence about a repository, not proof of product fit.
- A generated document is evidence of writing, not proof of runtime behavior.
- A source claim with no exact source is weak evidence.
- Unsupported implementation decisions must be `Proposed` or `Requires Owner Approval`.
