# Agent Orchestration

Use this reference before Build Mode or any multi-step implementation. The goal is to turn a product plan into a small accountable execution team.

## Execution Modes

Choose one mode and record it in `reports/agent-run.md`.

- **Native Subagent Mode**: Use available subagent, background thread, or task-spawning tools. Give each agent only the relevant story harness, specs, and acceptance criteria.
- **Sequential Role Fallback**: If real subagents are unavailable, run the roles sequentially in one thread. Use explicit role headings, re-read the relevant specs before each review role, and save each role output separately.

The fallback mode is acceptable, but it is not a license for self-approval. The implementer may explain its work, but review, UAT, and final acceptance must be written as separate role outputs.

## Required Roles

- **Product Manager**: Own product promise, target user, MVP scope, non-goals, success signal, and stop condition.
- **UX Designer**: Own user path, information architecture, UI direction, interaction states, and motion principles.
- **Architect**: Own module boundaries, data model, provider abstractions, security/privacy risks, and integration constraints.
- **Implementer**: Build one story within the allowed scope and report changed files plus behavior.
- **Reviewer**: Check code quality, spec compliance, regression risk, missing tests, and acceptance criteria.
- **Fixer**: Resolve important reviewer findings without expanding scope.
- **Design QA**: Inspect desktop/mobile screenshots, visual hierarchy, responsiveness, motion usefulness, and interaction clarity.
- **UAT Tester**: Run the core user path from the user's perspective and compare results to acceptance criteria.
- **Acceptance Owner**: Assemble evidence and recommend pass, revise, stop, or ask the user.

## Separation Of Duties

Follow these rules:

- The implementer cannot declare final pass.
- The reviewer cannot skip diff/spec review by trusting the implementer's summary.
- The fixer cannot close its own fixes without reviewer verification.
- Design QA is required for visible UI changes.
- UAT is required for core-flow changes.
- Acceptance Owner must cite evidence from checks, screenshots, role outputs, or known issues.

If a single agent performs multiple roles in fallback mode, it must reset context between roles by re-reading the story harness, changed files, and acceptance criteria.

## Story Harness Requirements

Each story harness must state:

- Story id and goal
- Source specs and acceptance files
- In-scope files or modules
- Out-of-scope changes
- Implementer task
- Reviewer checklist
- Design QA checklist when relevant
- UAT path when relevant
- Required commands and screenshots
- Expected output artifacts

Use `assets/story-harness.template.md`.

## Run Log Requirements

`reports/agent-run.md` must record:

- Execution mode
- Role assignments
- Story ids
- Role outputs
- Commands run
- Screenshots or artifact paths
- Pass/fail/revise status
- Blockers and user decisions needed

Use `assets/agent-run.template.md`.
