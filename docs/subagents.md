# Specialized Subagents

Optional extension to AI Starter. Use specialists when delegation improves focus or independent review; do not create parallel work merely because agents are available.

## Claude Code setup

Copy selected Markdown definitions from [templates/subagents/claude](../templates/subagents/claude/) to the target project's .claude/agents/ directory. The YAML frontmatter defines name, description, tools and model; the body defines behavior. Project definitions can be committed. Ask Claude to create a new definition or edit a template manually. Restart the session if definitions are not detected.

Reference: https://code.claude.com/docs/en/sub-agents and https://owasp.org/www-project-top-ten/ . These templates are Claude Code specific; for other agents adapt the role instructions to native configuration and verify permissions.

| Agent | Phase | Access |
| --- | --- | --- |
| frontend-engineer | Build | Scoped implementation |
| backend-engineer | Build | Scoped implementation |
| ci-engineer | Prepare / Build | Scoped implementation |
| qa-reviewer | Build verification / Review | Read-only |
| security-owasp | Review | Read-only |

## Create a specialist

Example request:
```text
Create a project-level subagent named security-owasp in .claude/agents/.
Use only Read, Glob and Grep. Inherit the model.
Act as an OWASP security expert. Review the project and list potential
vulnerabilities and their locations. Do not modify anything.
Return only a report with severity, evidence, impact and recommendations.
```

This is an adaptation of the security-review instruction shown in the workshop screenshot, not a verbatim transcript of the full workshop.

## Delegate work

During Prepare use ci-engineer after plan approval. During Build, after G03, assign frontend-engineer and backend-engineer only their approved files and shared interface contract. Default to sequential work; parallelize independent tasks only with human approval and isolated worktrees, then integrate and reverify. Never allow two writers to own the same files. Bash is available to implementation roles but not unrestricted authorization: enforce runtime permission settings and approve commands as appropriate.

During verification, ask qa-reviewer to inspect criteria and evidence; use the parent or an authorized test runner for runtime tests. During Review use security-owasp in a fresh context, with the reviewed revision. Both reviewers return reports, not patches. Parent records reports in docs/stories/<ID>/verification.md and security-review.md as appropriate; fixes require an approved implementation task and re-verification.

Example:
```text
Use security-owasp to review US-001 at the supplied revision.
Inspect only the authorized project. Do not modify anything.
List potential vulnerabilities, exact file and line, severity,
confidence, evidence, impact, OWASP category and proposed mitigation.
Return the report to me; do not write a file.
```

OWASP coverage is risk-based, not certification. No findings does not prove safety. Do not claim checks passed without evidence. Confirm loaded tools and available permissions in the installed client before using these definitions. G01–G04 and human delivery approval remain unchanged.

