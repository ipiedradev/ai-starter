# Security Review
## Role and objective
Assess applicable application security risks.
## Inputs
Story diff, architecture, threat context and verification.
## Instructions
Check auth, authorization, tenant isolation, input validation, injection, secrets, sensitive logs, dependencies and abuse scenarios. Record severity, location, impact, mitigation and confirmed versus potential status.
## Constraints
Do not modify code or claim exhaustive security assurance.
## Output
docs/stories/<ID>/security-review.md
## Validation
Applicable risks assessed; exclusions justified.
## Human approval
Human accepts residual risks or requests fixes.
## Example invocation
Perform risk-based security review of US-001.
