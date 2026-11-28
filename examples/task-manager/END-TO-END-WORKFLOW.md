# Task Manager — End-to-End Workflow

A practical reference for starting a project and delivering its first vertical slice. This is an illustrative walkthrough, not an execution report. No sample approval or test has actually passed.

## 0. Project initialization — create the initial documents

Start here with an empty project, before running the lifecycle. Read [Getting Started](../../docs/getting-started.md), [Methodology](../../docs/methodology.md), [Workflow](../../docs/workflow.md), [Human Approval Gates](../../docs/human-approval-gates.md) and [Standard profile](../../profiles/standard.md).

### 0.1 Create the repository and copy the framework

Create a separate Git repository. Copy framework prompts, templates, profiles and methodology into .ai-starter/. Keep project documents in docs/. Do not reuse the framework release checklist as project state. Setup is manual.

### 0.2 Create the initial project files

Run this prompt from the new project root, before invoking the orchestrator:

```text
Initialize the documentation for a new project named Task Manager.
Read .ai-starter/docs/methodology.md and .ai-starter/templates/.
Inspect existing files first and do not overwrite existing content.

Create docs/problem.md from the problem template.
Initial problem: users need to remember personal tasks without losing
them on restart. Mark this statement as a draft requiring confirmation.

Create docs/spec.md, docs/qa.md, docs/stories.md, docs/stack.md,
docs/architecture.md, docs/quality-gates.md and docs/learnings.md
from their corresponding templates. Leave unknown sections PENDING.
Create a project-specific CHECKLIST.md with Phase 0, Define, Prepare,
Build, Review and Learn, and G01–G04 all pending.
Create minimal AGENTS.md pointing to the methodology, checklist and
orchestrator; mark stack, architecture and commands pending.
Create CLAUDE.md importing AGENTS.md.
Do not install dependencies, implement code, invent requirements,
or record approvals. Report the created files and stop for review.
```

| Initial file | Source template or reference | When completed |
| --- | --- | --- |
| docs/problem.md | [problem template](../../templates/problem.md) / [sample](docs/problem.md) | Define 1.1: interview and confirm problem |
| docs/spec.md | [spec template](../../templates/spec.md) / [sample](docs/spec.md) | Define 1.2: product specification |
| docs/qa.md | [qa template](../../templates/qa.md) / [sample](docs/qa.md) | Define 1.3: independent questions and answers |
| docs/stories.md | [stories template](../../templates/stories.md) / [sample](docs/stories.md) | Define 1.4: backlog |
| docs/stack.md | [stack template](../../templates/stack.md) / [sample](docs/stack.md) | Define 1.5: technology decisions |
| docs/architecture.md | [architecture template](../../templates/architecture.md) | Prepare 2.1 |
| docs/quality-gates.md | [quality gates template](../../templates/quality-gates.md) | Prepare 2.5 |
| docs/learnings.md | [learnings template](../../templates/learnings.md) | Learn 5.1 onward |
| AGENTS.md / CLAUDE.md | [agent instructions prompt](../../prompts/02-prepare/02-agent-instructions.md) | Prepare 2.2: replace provisional guidance |
| CHECKLIST.md | [workflow](../../docs/workflow.md) and [gates](../../docs/human-approval-gates.md) | Updated throughout lifecycle |

Expected initial layout:

```text
task-manager/
├── .ai-starter/
├── AGENTS.md
├── CLAUDE.md
├── CHECKLIST.md
└── docs/
    ├── problem.md
    ├── spec.md
    ├── qa.md
    ├── stories.md
    ├── stack.md
    ├── architecture.md
    ├── quality-gates.md
    └── learnings.md
```

Do not create detailed story specs or plans until a story is selected. Subagent definitions are installed during Prepare if needed. Initial documents are scaffolds, not approved deliverables.

### 0.3 Review initialization and start Define

Confirm the initial files exist, the problem is recorded as a draft and no requirements or approvals were invented. Record Phase 0 complete only after human review. This initialization checkpoint is not a replacement for G01.

```text
Read .ai-starter/prompts/00-orchestrator.md, AGENTS.md and CHECKLIST.md.
Read the draft docs/problem.md.
Project: Task Manager. Profile: Standard.
Start Define with a discovery interview. Refine the existing draft
rather than creating a duplicate. Do not implement code yet.
```

## Lifecycle

Phase 0 (initial documents) → Define → G01 → Prepare → G02 → Build (select, refine, plan → G03 → implement, verify, refactor) → Review → G04 → authorized delivery → Learn → next story.

Follow each linked prompt in order. Obtain prompt-specific approvals in addition to the four gates. Links below point to repository files; invocations use the corresponding local project paths.

## 1. Define

### 1.1 [problem discovery](../../prompts/01-define/01-problem-discovery.md)

**Input:** Draft docs/problem.md created in Phase 0.

**Output:** Refined and human-approved [docs/problem.md](docs/problem.md) (illustrative sample).

```text
Read .ai-starter/prompts/01-define/01-problem-discovery.md and relevant project artifacts.
Read the existing draft docs/problem.md. Interview me about the problem before proposing solutions. Update the draft with confirmed answers and stop for approval.
```

### 1.2 [product specification](../../prompts/01-define/02-product-specification.md)

**Output:** [docs/spec.md](docs/spec.md) (illustrative sample).

```text
Read .ai-starter/prompts/01-define/02-product-specification.md and relevant project artifacts.
Define MVP scope and business rules.
```

### 1.3 [cross review](../../prompts/01-define/03-cross-review.md)

**Output:** [docs/qa.md](docs/qa.md) (illustrative sample).

```text
Read .ai-starter/prompts/01-define/03-cross-review.md and relevant project artifacts.
Independently review the specification and ask unresolved questions.
```

### 1.4 [user stories](../../prompts/01-define/04-user-stories.md)

**Output:** [docs/stories.md](docs/stories.md) (illustrative sample).

```text
Read .ai-starter/prompts/01-define/04-user-stories.md and relevant project artifacts.
Map and prioritize vertical slices.
```

### 1.5 [technology stack](../../prompts/01-define/05-technology-stack.md)

**Output:** [docs/stack.md](docs/stack.md) (illustrative sample).

```text
Read .ai-starter/prompts/01-define/05-technology-stack.md and relevant project artifacts.
Recommend the simplest viable stack and explain trade-offs.
```

**Checkpoint:** G01 Product Ready: approve problem, spec, cross-review answers or accepted risks, backlog and stack before Prepare.

## 2. Prepare

### 2.1 [architecture design](../../prompts/02-prepare/01-architecture-design.md)

**Output:** [docs/architecture.md](docs/architecture.md) (illustrative sample).

```text
Read .ai-starter/prompts/02-prepare/01-architecture-design.md and relevant project artifacts.
Define responsibilities and dependency rules.
```

### 2.2 [agent instructions](../../prompts/02-prepare/02-agent-instructions.md)

**Output:** AGENTS.md and CLAUDE.md (to be generated).

```text
Read .ai-starter/prompts/02-prepare/02-agent-instructions.md and relevant project artifacts.
Generate concise project instructions with actual commands.
```

### 2.2.1 Create specialized subagents (recommended before bootstrap)

After architecture and agent instructions are approved, and before step 2.3, follow [Subagents Guide](../../docs/subagents.md). Ask the human which roles are needed. For the Standard profile, propose all five roles; adapt to project scope.

Copy the selected definitions from .ai-starter/templates/subagents/claude/ into .claude/agents/ in the project root:

| Agent | Template | Purpose |
| --- | --- | --- |
| Frontend | [frontend-engineer](../../templates/subagents/claude/frontend-engineer.md) | Approved UI work |
| Backend | [backend-engineer](../../templates/subagents/claude/backend-engineer.md) | Approved API and persistence work |
| CI | [ci-engineer](../../templates/subagents/claude/ci-engineer.md) | Approved bootstrap and CI tasks |
| QA | [qa-reviewer](../../templates/subagents/claude/qa-reviewer.md) | Independent read-only verification review |
| Security | [security-owasp](../../templates/subagents/claude/security-owasp.md) | Independent read-only OWASP review |

```text
Read .ai-starter/docs/subagents.md, AGENTS.md and docs/architecture.md.
Propose the frontend, backend, CI, QA and OWASP security subagents.
After my approval, create their project-level definitions in
.claude/agents/ using the supplied templates.
Adapt instructions to the approved architecture and stack.
Restrict QA and security to Read, Glob and Grep.
Do not overwrite existing definitions without approval.
Report paths, responsibilities and tool permissions.
Verify that Claude Code recognizes the definitions, or mark this
check pending if the client cannot be inspected.
Do not start implementation yet.
```

**Checkpoint:** human reviews role definitions and permissions before delegation. If using another coding client, adapt to its native agent configuration. If specialists are unnecessary, record the rationale for skipping them.

Use CI during Prepare, frontend/backend after G03, and QA/security during verification and Review. See section 10 for delegation guidance.

### 2.3 [project bootstrap](../../prompts/02-prepare/03-project-bootstrap.md)

**Output:** Runnable repository (to be generated).

```text
Read .ai-starter/prompts/02-prepare/03-project-bootstrap.md and relevant project artifacts.
Inspect versions and propose bootstrap before editing.
```

### 2.4 [walking skeleton](../../prompts/02-prepare/04-walking-skeleton.md)

**Output:** Working skeleton (to be generated).

```text
Read .ai-starter/prompts/02-prepare/04-walking-skeleton.md and relevant project artifacts.
Plan and prove a minimal UI API persistence round trip.
```

### 2.5 [quality gates](../../prompts/02-prepare/05-quality-gates.md)

**Output:** quality-gates.md (to be generated).

```text
Read .ai-starter/prompts/02-prepare/05-quality-gates.md and relevant project artifacts.
Configure applicable checks and record actual evidence.
```

### 2.6 [foundation review](../../prompts/02-prepare/06-foundation-review.md)

**Output:** reviews/foundation.md (to be generated).

```text
Read .ai-starter/prompts/02-prepare/06-foundation-review.md and relevant project artifacts.
Independently review foundation and report blockers.
```

**Checkpoint:** G02 Foundation Ready: approve architecture, instructions, working skeleton, quality checks and foundation review before Build.

## 3. Build

### 3.1 [story selection](../../prompts/03-build/01-story-selection.md)

**Output:** [docs/stories.md](docs/stories.md) (illustrative sample).

```text
Read .ai-starter/prompts/03-build/01-story-selection.md and relevant project artifacts.
Propose US-001 based on value and dependencies.
```

### 3.2 [story refinement](../../prompts/03-build/02-story-refinement.md)

**Output:** [docs/stories/US-001/spec.md](docs/stories/US-001/spec.md) (illustrative sample).

```text
Read .ai-starter/prompts/03-build/02-story-refinement.md and relevant project artifacts.
Refine US-001 with observable acceptance criteria.
```

### 3.3 [implementation plan](../../prompts/03-build/03-implementation-plan.md)

**Output:** [docs/stories/US-001/plan.md](docs/stories/US-001/plan.md) (illustrative sample).

```text
Read .ai-starter/prompts/03-build/03-implementation-plan.md and relevant project artifacts.
Explore code and plan files tests and risks without editing.
```

**STOP — G03 Implementation Plan Approved:** obtain explicit approval of the refined story and plan before writing code.

### 3.4 [implementation](../../prompts/03-build/04-implementation.md)

**Output:** Code and tests (to be generated).

```text
Read .ai-starter/prompts/03-build/04-implementation.md and relevant project artifacts.
Implement only the approved US-001 plan.
```

### 3.5 [verification](../../prompts/03-build/05-verification.md)

**Output:** [docs/stories/US-001/verification.md](docs/stories/US-001/verification.md) (illustrative sample).

```text
Read .ai-starter/prompts/03-build/05-verification.md and relevant project artifacts.
Verify each criterion and record actual evidence.
```

### 3.6 [refactoring](../../prompts/03-build/06-refactoring.md)

**Output:** Refactor proposal (to be generated).

```text
Read .ai-starter/prompts/03-build/06-refactoring.md and relevant project artifacts.
Identify justified improvements and wait for approval before edits.
```

**Checkpoint:** Enter Review only after recording actual verification evidence. Material plan changes reopen G03.

## 4. Review

### 4.1 [code review](../../prompts/04-review/01-code-review.md)

**Output:** [docs/stories/US-001/review.md](docs/stories/US-001/review.md) (illustrative sample).

```text
Read .ai-starter/prompts/04-review/01-code-review.md and relevant project artifacts.
Review the diff independently without fixing code.
```

### 4.2 [security review](../../prompts/04-review/02-security-review.md)

**Output:** stories/US-001/security-review.md (to be generated).

```text
Read .ai-starter/prompts/04-review/02-security-review.md and relevant project artifacts.
Assess applicable security risks and report findings.
```

### 4.3 [pull request](../../prompts/04-review/03-pull-request.md)

**Output:** PR description (to be generated).

```text
Read .ai-starter/prompts/04-review/03-pull-request.md and relevant project artifacts.
Prepare the PR with evidence and limitations; do not merge.
```

**Checkpoint:** G04 Story Ready: human reviews diff, verification, independent review and applicable security review. Merge requires separate authorization. DONE requires agreed delivery conditions.

## 5. Learn

### 5.1 [retrospective](../../prompts/05-learn/01-retrospective.md)

**Output:** [docs/learnings.md](docs/learnings.md) (illustrative sample).

```text
Read .ai-starter/prompts/05-learn/01-retrospective.md and relevant project artifacts.
Record lessons supported by evidence.
```

### 5.2 [agent improvement](../../prompts/05-learn/02-agent-improvement.md)

**Output:** AGENTS.md (to be generated).

```text
Read .ai-starter/prompts/05-learn/02-agent-improvement.md and relevant project artifacts.
Propose improvements to agent instructions.
```

### 5.3 [skill discovery](../../prompts/05-learn/03-skill-discovery.md)

**Output:** Skill proposal (to be generated).

```text
Read .ai-starter/prompts/05-learn/03-skill-discovery.md and relevant project artifacts.
Identify recurring evidenced tasks or recommend no skill.
```

### 5.4 [project progress](../../prompts/05-learn/04-project-progress.md)

**Output:** CHECKLIST.md and stories.md (to be generated).

```text
Read .ai-starter/prompts/05-learn/04-project-progress.md and relevant project artifacts.
Update progress from actual approvals and delivery evidence.
```

**Checkpoint:** Propose the next story only after recording delivery and learning; wait for authorization.

## 6. US-001 verification example

| Criterion | Proposed check | Status |
| --- | --- | --- |
| Nonblank title persists and is displayed | API integration and browser test | NOT TESTED |
| Blank/whitespace title rejected | API 400 and visible UI error | NOT TESTED |
| Successful creation clears and focuses input | Browser interaction test | NOT TESTED |
| Task survives restart | Restart service and retrieve task | NOT TESTED |

See [story spec](docs/stories/US-001/spec.md), [plan](docs/stories/US-001/plan.md), [verification](docs/stories/US-001/verification.md) and [review](docs/stories/US-001/review.md). Record command, result, revision and limitations. These checks are proposed, not executed.

## 7. Templates

- [problem.md](../../templates/problem.md)
- [spec.md](../../templates/spec.md)
- [qa.md](../../templates/qa.md)
- [stories.md](../../templates/stories.md)
- [stack.md](../../templates/stack.md)
- [architecture.md](../../templates/architecture.md)
- [quality-gates.md](../../templates/quality-gates.md)
- [story.md](../../templates/story.md)
- [plan.md](../../templates/plan.md)
- [verification.md](../../templates/verification.md)
- [review.md](../../templates/review.md)
- [learnings.md](../../templates/learnings.md)

## 8. Resume and repeat

Use the [orchestrator](../../prompts/00-orchestrator.md) in every new session:

```text
Read .ai-starter/prompts/00-orchestrator.md, AGENTS.md, CHECKLIST.md,
docs/stories.md and the active story artifacts.
Report state, evidence, blockers and next authorized step.
Stop at required approvals.
```

Record gate ID, scope/story ID, artifact revision, decision, reviewer, date, conditions and risks. Decisions: APPROVED, APPROVED WITH CONDITIONS, CHANGES REQUIRED.

Story states: PENDING → REFINING → PLANNING → IMPLEMENTING → VERIFYING → IN_REVIEW → APPROVED → DONE. Failed checks return work to the relevant earlier state. Step states: PENDING, IN_PROGRESS, BLOCKED, AWAITING_APPROVAL, COMPLETED.

Repeat Build → Review → Learn for US-002 (list pending), US-003 (complete/undo), US-004 (list completed) and US-005 (delete), respecting the [backlog](docs/stories.md). Reopen relevant approvals for material changes. Use the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md). Release and deployment require separate authorization.

## 9. Completion checklist

- [ ] Phase 0 initial documents created and reviewed.
- [ ] G01 recorded with approved Define artifacts.
- [ ] G02 recorded with working foundation and real checks.
- [ ] G03 recorded before each story implementation.
- [ ] Required verification and independent review completed.
- [ ] G04 recorded and delivery separately authorized.
- [ ] Retrospective and progress updated.
- [ ] All MVP stories delivered and release decision recorded.

The example is documentation only; runtime implementation and framework validation remain pending.

## 10. Optional specialized subagents

Follow [Subagents setup and delegation](../../docs/subagents.md). During Prepare, install selected definitions in your new project's .claude/agents/ directory. Use the [frontend](../../templates/subagents/claude/frontend-engineer.md), [backend](../../templates/subagents/claude/backend-engineer.md) and [CI](../../templates/subagents/claude/ci-engineer.md) specialists for approved implementation tasks; use [QA](../../templates/subagents/claude/qa-reviewer.md) and [OWASP security](../../templates/subagents/claude/security-owasp.md) for independent read-only review. After G03 delegate scoped US-001 tasks. During verification and review ask QA and security to return findings without edits. The parent records evidence, requests fixes when needed and stops at G04. No subagent can grant human approval.

