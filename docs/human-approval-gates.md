# Human Approval Gates

Agents propose and verify; humans authorize consequential transitions. Approval is explicit and scoped to the reviewed artifact or revision.

| Gate | Required evidence | Authorizes |
| --- | --- | --- |
| G01 Product Ready | Problem, product spec, cross-review answers or accepted risks, backlog and stack | Prepare |
| G02 Foundation Ready | Architecture, agent instructions, working skeleton, applicable quality checks and foundation review | Story development |
| G03 Implementation Plan Approved | Refined story, acceptance criteria, repository exploration, affected files, tests and risks | Implementation of that story |
| G04 Story Ready | Diff, verification evidence, independent review, applicable security review and resolved blockers | Story acceptance; merge only if separately authorized |

## Approval record
Record gate ID, scope/story ID, artifact revision or commit, decision, reviewer, date, conditions and outstanding risks in the project checklist or relevant story document. Do not invent reviewer identities or dates.

Decisions: APPROVED, APPROVED WITH CONDITIONS, CHANGES REQUIRED. Conditions must be resolved or explicitly accepted before proceeding where they affect the authorized scope.

## Stop conditions
Missing approval, unresolved blockers, failed required checks, scope deviation, unexpected destructive operations or unavailable evidence require a stop and human decision. Approval of one story does not authorize another. Approval of implementation does not authorize deployment.

## Reapproval
Material changes to approved requirements, architecture or plan invalidate the affected approval. Present the changes and obtain a new decision. Minor editorial changes need not reopen approval if meaning is unchanged.

## Review independence
Use a fresh agent context or independent reviewer when practical. Reviewers report findings without modifying implementation. Human review remains required even when automated checks pass.
