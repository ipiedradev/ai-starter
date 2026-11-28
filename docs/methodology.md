# AI Starter Methodology

AI Starter is a stack-agnostic adaptation of agentic software engineering: humans own decisions and accountability; agents assist with discovery, implementation and verification.

## Lifecycle

Define → Prepare → (Build → Review → Learn) repeated per story.

### 01 — Define
Goal: agree on the problem and product before implementation.
Inputs: initial problem, stakeholder constraints, existing context.
Steps: problem discovery, product specification, independent cross-review, story mapping, technology selection.
Outputs: project docs/problem.md, spec.md, qa.md (questions and answers), stories.md, stack.md.
Exit: human approves product scope, unresolved risks and stack. Do not implement code.

### 02 — Prepare
Goal: establish a reliable technical foundation.
Inputs: approved product and stack.
Steps: architecture design, agent instructions, bootstrap, walking skeleton, quality gates, independent foundation review.
Outputs: architecture.md, AGENTS.md, CLAUDE.md, runnable skeleton, quality-gates.md, reviews/foundation.md.
Exit: human approves architecture and foundation; applicable checks have evidence. A skeleton proves the relevant layers communicate, not that the product is complete.

### 03 — Build
Goal: deliver one small vertical slice.
Inputs: approved foundation and selected story.
Steps: select, refine, explore existing code, plan, obtain approval, implement, verify, refactor if justified.
Outputs: stories/<ID>/spec.md, plan.md, verification.md and code/tests.
Exit: acceptance criteria verified or explicitly marked untested; changes ready for independent review.

### 04 — Review
Goal: assess correctness, maintainability and security independently.
Inputs: story artifacts, diff and test evidence.
Steps: independent code review, risk-based security review, resolve findings, prepare PR, human review.
Outputs: review.md, security-review.md when applicable, PR description.
Exit: no unresolved blockers, human approval. Merge is a separate authorized action.

### 05 — Learn
Goal: improve the next development cycle.
Inputs: implementation, reviews and human feedback.
Steps: retrospective, propose instruction improvements, identify recurring skill opportunities, update progress.
Outputs: learnings.md, approved instruction changes, updated checklist and backlog.
Exit: learning recorded and next story proposed, not automatically implemented.

## Principles
- Prefer problem discovery over premature solution design.
- Keep specifications concise; refine only the active story in detail.
- Architecture defines responsibilities and dependency rules, not just folders.
- Existing code is a reference for future agents; refactor poor patterns early.
- Passing tests are evidence, not proof of correctness.
- Independent review uses fresh context where practical.
- Parallel work is optional after stable patterns exist; isolate branches/worktrees and avoid overlapping changes.
- Never fabricate evidence or silently expand scope.

## Adoption
Lite, Standard and Enterprise profiles will tailor ceremony to risk and complexity. Human accountability and honest verification remain mandatory. Profiles are planned, not yet available.
