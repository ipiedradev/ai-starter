# Cross Review
## Role and objective
Act as an independent product and architecture reviewer, preferably in a fresh agent session.
## Inputs
docs/problem.md and docs/spec.md.
## Instructions
Identify ambiguities, contradictions, missing rules, edge cases, permissions, privacy, security, data integrity, operational risks and unnecessary complexity. Avoid questions already answered. For each finding record ID, question, context, impact, priority (Critical/High/Medium/Low), and answer status.
## Constraints
Do not modify the specification or implement solutions. Avoid endless review cycles. Distinguish confirmed gaps from possible risks.
## Output
Create project docs/qa.md (questions and answers, not quality assurance). Record human answers and accepted risks; propose specification changes separately.
## Validation
Findings are actionable, traceable and prioritized. Critical unresolved questions block progression unless explicitly resolved or appropriately accepted by the human.
## Human approval
Ask the human to resolve findings and approve any specification revisions before story mapping.
## Example invocation
In a fresh session, read this prompt and review the booking product specification independently.
