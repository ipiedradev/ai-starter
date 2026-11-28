# Development Workflow

## State model
Track each step as PENDING, IN_PROGRESS, BLOCKED, AWAITING_APPROVAL, or COMPLETED. Track stories as PENDING, REFINING, PLANNING, IMPLEMENTING, VERIFYING, IN_REVIEW, APPROVED, or DONE. A failed check returns work to the relevant earlier state. DONE means the agreed delivery conditions are met, including merge if required.

## Transitions
- Define → Prepare: Product Ready approval.
- Prepare → Build: Foundation Ready approval.
- Planning → Implementing: Implementation Plan Approved.
- Verifying → In Review: actual verification evidence recorded.
- In Review → Approved: Story Ready approval.
- Approved → Done: authorized delivery and required checks.
- Review → Learn: capture feedback and update project state.
- Learn → next story: propose selection and wait for authorization.

## Story artifacts
Use docs/stories.md as the backlog and docs/stories/<ID>/ for the active story's spec.md, plan.md, verification.md, review.md and optional security-review.md. IDs are stable. Keep detailed plans only for selected stories.

## Evidence
Record command, result, relevant commit or diff, and limitations. Acceptance criteria use PASS, FAIL or NOT TESTED. Never treat an unexecuted check as passed. Block on failed required checks unless a human explicitly approves a documented exception.

## Change control
When requirements, architecture or approved scope change, record the reason and affected artifacts, reopen the relevant approval and reverify. Do not silently modify acceptance criteria to fit code.

## Parallelism
Default to one story at a time. With human approval, independent stories may run in isolated branches/worktrees after foundation patterns are stable. Review dependencies and integration conflicts before merge.

## Session report
Report current phase, step, active story, completed work, blockers, evidence, required approval and next recommended action. Conversational commands such as status, next, approve and verify are conventions, not executable CLI commands.
