# Agent Map: <Project / MVP>

## Execution Mode

- Mode: Native Subagent Mode / Sequential Role Fallback
- Reason:
- Orchestrator:
- Native split tools checked:
- Fallback allowed: Yes / No
- Fallback reason, if any:
- Single writer lock:
- Write-capable role:
- Read-only roles:

## Role Contracts

| Role | Owns | Input | Output | Cannot Approve |
| --- | --- | --- | --- | --- |
| Product Manager | Product promise, scope, non-goals | Product brief, user request | Product decision notes | Code correctness |
| UX Designer | Flow, IA, interaction states | Product spec, references | UX/design direction notes | Engineering quality |
| Architect | Boundaries, data, providers, risks | Specs, codebase map | Architecture notes | Product-market fit |
| Implementer | One story implementation | Story harness | Diff summary, changed files | Final acceptance |
| Reviewer | Spec compliance, regressions | Diff, specs, acceptance | Findings, pass/fail for code review | Its own fixes |
| Fixer | Resolve findings | Reviewer findings | Fix summary | Final acceptance |
| Design QA | Visual and interaction quality | Screenshots, UX spec | Design findings | Code quality |
| UAT Tester | Core user path | Preview, acceptance criteria | UAT result | Code quality |
| Acceptance Owner | Evidence package | All role outputs | Pass/revise/stop recommendation | Unverified claims |

## Current Stories

| Story | Implementer | Reviewer | Design QA | UAT | Status |
| --- | --- | --- | --- | --- | --- |
| 001 | | | | | Not started |
