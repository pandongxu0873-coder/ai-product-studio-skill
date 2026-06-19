# AI Product Studio Skill

AI Product Studio is a Codex skill for running an end-to-end AI product workflow: discovery, product hypothesis, UI/UX direction, PRD/story breakdown, implementation harness, UAT, preview validation, acceptance package, and retro.

It is designed for founders, PMs, and product engineers who want an AI agent to keep product work structured instead of jumping straight from an idea to messy code.

## What It Does

- Turns vague product ideas into a product hypothesis and MVP path.
- Supports direct product mode when the user already knows what to build.
- Generates UI/UX direction gates before implementation.
- Creates project harness artifacts such as `AGENTS.md`, `specs/`, `stories/`, `acceptance/`, and `reports/`.
- Adds an agent orchestration layer for Product Manager, UX Designer, Architect, Implementer, Reviewer, Fixer, Design QA, UAT Tester, and Acceptance Owner.
- Separates implementation, review, design QA, UAT, and acceptance evidence so the implementer cannot self-approve final acceptance.
- Defaults to native subagent splitting for non-trivial Build Mode work; users do not need to explicitly ask for it.
- Uses a single writer rule so native subagents can split review and UAT without multiple agents editing the same checkout at once.
- Produces an acceptance package instead of a vague "done" message.

## Repository Structure

```text
ai-product-studio/
  SKILL.md
  agents/
    openai.yaml
  assets/
    agent-map.template.md
    agent-run.template.md
    acceptance-package.template.md
    project-structure.template.md
    story-harness.template.md
    subagent-prompt.template.md
  references/
    agent-orchestration.md
    stage-gates.md
```

The `ai-product-studio/` folder is the actual skill. The root `README.md` and `LICENSE` are only for the GitHub repository.

## Installation

Clone this repository and copy the skill folder into your Codex skills directory:

```bash
git clone https://github.com/pandongxuhermes/ai-product-studio-skill.git
mkdir -p ~/.codex/skills
cp -R ai-product-studio-skill/ai-product-studio ~/.codex/skills/
```

Restart Codex or start a new session so the skill can be discovered.

## Example Prompts

```text
Use $ai-product-studio. I have an idea for a personal memory app. Help me turn it into a buildable MVP.
```

```text
Use $ai-product-studio. I do not have an idea today, but I want to spend token budget exploring AI product opportunities.
```

```text
Use $ai-product-studio. This project is halfway built. Add a product harness without rewriting the existing app.
```

## Intended Workflow

1. Clarify the product promise and target user.
2. Define the first demo moment and riskiest assumption.
3. Generate or lock a UI/UX direction.
4. Write PRD, UX, architecture, stories, and acceptance criteria.
5. Create an agent map, run a native split capability probe, and write story harnesses.
6. Run a harnessed implementation loop with independent review.
7. Validate with build, tests, flow checks, screenshots, and known issues.
8. Hand off an acceptance package.
9. Run a post-MVP retro after the user tries it.

## Notes

This skill references complementary workflow ideas such as product calibration, design harnesses, BMAD-style planning, and harness-style engineering. It does not require any one external framework to run.

## License

MIT
