# AI Product Studio Stage Gates

Use these gates to decide whether to continue, pause, or ask the user.

## Gate 0: Product Legibility

Pass when:

- Target user is named.
- Current workaround is plausible.
- Product promise is one sentence.
- First demo moment is clear.

Ask the user if these cannot be inferred.

## Gate 1: Direction Selection

Pass when:

- Three UI/UX directions have been generated or a direction is already provided.
- One direction is selected.
- UX skeleton is locked.

Do not implement a large UI before this gate unless the user explicitly asks.

## Gate 2: MVP Scope

Pass when:

- MVP scope is limited to the first demo moment.
- Non-goals are written.
- Acceptance criteria exist.

## Gate 3: Agent Orchestration Harness

Pass when:

- Project map/rules exist.
- Required agent roles are written under `agents/` or listed in the run plan.
- Native split capability has been probed and recorded.
- Execution mode is declared: native subagents/background threads or sequential role fallback.
- Sequential role fallback has a concrete reason if used.
- Fallback reason is not "user did not explicitly ask for subagents".
- Single writer lock is declared for local checkout work.
- Stories are small and implementable.
- Story harnesses define input, allowed scope, acceptance criteria, and checks.
- Verification commands are known or defined.
- Review, design QA, UAT, and acceptance ownership are separate from implementation.

Do not continue to Build Mode if native splitting is available but ignored, if file conflict risk is used instead of a single writer lock, or if the implementer is also the only reviewer or final judge.

## Gate 4: Implementation Review Evidence

Pass when:

- Implementer reports changed files and behavior.
- Reviewer checks the diff against specs and acceptance criteria.
- Important findings have either been fixed or explicitly accepted as known issues.
- Fix verification is performed by reviewer, not implementer.
- `reports/agent-run.md` records role outputs and statuses.

## Gate 5: UAT Evidence

Pass when:

- Core flow works.
- Desktop and mobile have screenshots.
- Build/test/check commands have evidence.
- Known issues are listed honestly.

## Gate 6: Founder Acceptance

Pass when the user can answer yes to at least one:

- I would show this to someone.
- I want to keep using this.
- I can see the next version clearly.

Fail does not mean the project is bad. It means continue with redesign, pivot, or pause rather than scaling development.
