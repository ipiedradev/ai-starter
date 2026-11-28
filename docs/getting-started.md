# Getting Started

## Prerequisites
A Git repository, an AI coding agent, a human product owner/reviewer, and access to the tools required by the selected stack. No specific language or framework is required.

## Start a project
1. Create a repository from AI Starter once template mode is enabled, or copy its framework files into a new repository.
2. Keep framework documentation separate from generated product documentation. Recommended layout: .ai-starter/ for framework prompts, templates and methodology; docs/ for product artifacts; root AGENTS.md, CLAUDE.md and CHECKLIST.md for project-specific state.
3. Describe the problem, users and constraints. Do not assume the initial solution is correct.
4. Run Define prompts in order and obtain product approval.
5. Run Prepare prompts and verify the walking skeleton.
6. Select one story and repeat Build, Review and Learn.

## Initial conversation
Example:
> Read the AI Starter methodology. We need to reduce scheduling conflicts for sports facilities currently using spreadsheets and messaging. Start problem discovery. Ask questions before proposing a solution.

Once the orchestrator is available:
> Read .ai-starter/prompts/00-orchestrator.md and CHECKLIST.md. Inspect project state and propose the next authorized step.

## Resume a session
Read project instructions, checklist, active story and recorded approvals. Verify evidence rather than relying on chat history. Stop if approval or required information is missing.

## Current availability
AI Starter is under development. Prompts, templates, profiles, the orchestrator and the reference project are roadmap items until published. There is no CLI or automated orchestration yet. The layout above is a recommended manual setup, not an implemented installer.
