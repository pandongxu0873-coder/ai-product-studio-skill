# Agent Orchestration

Use this reference before Build Mode or any multi-step implementation. The goal is to turn a product plan into a small accountable execution team.

## Mode Selection Protocol

Start here before choosing an execution mode.

1. Probe available tools for native task splitting:
   - subagent or multi-agent tools
   - background thread creation
   - Codex thread creation or fork tools
   - task-spawning or delegation tools
2. Record the exact tools found or missing in `reports/agent-run.md`.
3. Choose **Native Subagent Mode** when any native split is available and the work is larger than a tiny Level 1-2 edit.
4. Choose **Sequential Role Fallback** only when native splitting is unavailable, native splitting fails, or the user explicitly asks to stay in one thread.
5. If fallback is used, record the concrete reason. "Faster", "simpler", or "I can do it myself" are not valid fallback reasons.
6. Do not require an explicit user request to choose Native Subagent Mode. "The user did not explicitly ask for subagents" is not a valid fallback reason.
7. Do not treat local-file conflict risk as a sufficient fallback reason. Use the Single Writer Rule instead.

## Execution Modes

Choose one mode and record it in `reports/agent-run.md`.

- **Native Subagent Mode**: Use available subagent, background thread, or task-spawning tools. Give each agent only the relevant story harness, specs, and acceptance criteria.
- **Sequential Role Fallback**: If real subagents are unavailable, run the roles sequentially in one thread. Use explicit role headings, re-read the relevant specs before each review role, and save each role output separately.

Native Subagent Mode is preferred for Build Mode. The fallback mode is acceptable, but it is not a license for self-approval. The implementer may explain its work, but review, UAT, and final acceptance must be written as separate role outputs.

## Single Writer Rule

Native subagent mode does not require multiple agents to edit the same checkout at the same time.

Use these rules:

- Only one write-capable role may touch the local checkout at a time.
- Product Manager, UX Designer, Architect, Reviewer, Design QA, UAT Tester, and Acceptance Owner are read-only by default.
- Implementer and Fixer are write-capable roles, but they must run serially unless separate worktrees or branches are available.
- If parallel implementation is useful, create separate worktrees or branches and merge deliberately.
- If multiple roles need the same frontend files, assign one Implementer and run Reviewer, Design QA, and UAT as separate read-only agents.
- File conflict risk justifies serialized native subagents or worktrees; it does not by itself justify skipping native subagents.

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

## Native Subagent Minimums

For non-trivial Build Mode work:

- Split Implementer and Reviewer into separate native agents/threads when possible.
- Split Design QA into its own native agent/thread for visible UI changes when possible.
- Split UAT Tester into its own native agent/thread for core-flow changes when possible.
- Keep Acceptance Owner in the orchestrator thread unless a dedicated acceptance agent is available.
- Mark write-capable roles and read-only roles before launching subagents.
- Give each subagent `assets/subagent-prompt.template.md` filled with only the relevant task context.
- Do not send hidden reasoning, unrelated specs, or broad rewrite permission to subagents.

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
Use `assets/subagent-prompt.template.md` when creating native subagent prompts.

## Run Log Requirements

`reports/agent-run.md` must record:

- Execution mode
- Capability probe result
- Native split attempt result or fallback reason
- Role assignments
- Story ids
- Role outputs
- Commands run
- Screenshots or artifact paths
- Pass/fail/revise status
- Blockers and user decisions needed

Use `assets/agent-run.template.md`.
