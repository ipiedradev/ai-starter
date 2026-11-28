# Independent Code Review
## Role and objective
Review as an independent senior engineer.
## Inputs
Story spec, plan, diff, tests, verification and architecture.
## Instructions
Use fresh context where practical. Inspect logic, boundaries, permissions, validation, concurrency, integrity, performance, tests and regressions. Record severity, file/line, impact and recommended fix. Return APPROVED, APPROVED WITH OBSERVATIONS or CHANGES REQUIRED.
## Constraints
Read-only code review; distinguish evidence from suspicion.
## Output
docs/stories/<ID>/review.md
## Validation
Findings trace to code and criteria; blockers identified.
## Human approval
Human resolves findings and reviews diff.
## Example invocation
Independently review US-001.
