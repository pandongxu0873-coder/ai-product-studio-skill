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

## Gate 3: Engineering Harness

Pass when:

- Project map/rules exist.
- Stories are small and implementable.
- Verification commands are known or defined.
- Review is separate from implementation.

## Gate 4: UAT Evidence

Pass when:

- Core flow works.
- Desktop and mobile have screenshots.
- Build/test/check commands have evidence.
- Known issues are listed honestly.

## Gate 5: Founder Acceptance

Pass when the user can answer yes to at least one:

- I would show this to someone.
- I want to keep using this.
- I can see the next version clearly.

Fail does not mean the project is bad. It means continue with redesign, pivot, or pause rather than scaling development.
