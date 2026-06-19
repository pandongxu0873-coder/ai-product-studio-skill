---
name: ai-product-studio
description: End-to-end AI product workflow for taking vague ideas, spare token budget, or a concrete product concept through discovery, product hypothesis, UI/UX directions, PRD/story breakdown, harnessed implementation, UAT, deployment preview, acceptance package, and post-MVP retro. Use when the user wants an automated product build loop, a "go work while I am away" product workflow, or to combine Product Discovery Lab, Cheat on Product, Product Design Harness, BMAD-style planning, and Superpowers/Harness-style engineering.
---

# AI Product Studio

Use this skill as the top-level orchestrator for AI-assisted product creation. It turns product work into a sequence of artifacts, gates, implementation loops, and acceptance evidence.

## Operating Model

The user is the product owner. AI does the exploration, drafting, implementation, testing, review, and packaging. The user should mainly decide:

- Which direction to pursue
- Whether a structural product change is allowed
- Whether the acceptance package passes

## Modes

Choose the mode from the request:

- **Discovery Mode**: user has no idea, wants to burn tokens, wants product opportunities. Use `$product-discovery-lab`.
- **Direct Product Mode**: user already has a concrete product idea. Do not run broad discovery. Confirm the product promise, target user, MVP scope, and biggest risk, then continue to design directions and build planning.
- **MVP Mode**: user has a product idea but no clear spec. Create hypothesis, design directions, and MVP brief.
- **Build Mode**: user has chosen direction/spec. Execute harnessed implementation.
- **Iteration Mode**: user is reacting to an existing MVP. Classify changes by design/product level and avoid unnecessary rewrites.
- **Retro Mode**: MVP has been shown or used. Compare original hypothesis with evidence and decide next step.

## End-To-End Flow

### 0. Explore Or Receive Product Idea

If no product idea exists, use Product Discovery Lab to produce ranked opportunities and one recommended MVP.

If an idea exists, skip broad discovery. Do not spend tokens generating unrelated ideas. Run a concise product confirmation instead:

- Restate the product in one sentence
- Identify target user and current workaround
- Name the first demo moment
- Name the riskiest assumption
- Define MVP scope and non-goals

Then continue directly to UI/UX directions or PRD/story breakdown.

### 1. Product Hypothesis

Use Cheat on Product principles:

- Target user
- Current workaround
- Product promise
- Core behavior expected to change
- Primary success signal
- Stop condition
- Biggest contrary evidence

Do not require external users before MVP exploration. Use Founder Taste + Light Evidence for early products.

### 2. UI/UX Direction

Use Product Design Harness:

- Generate three distinct UI/UX directions
- Recommend one
- Wait for selection unless the user has already given a clear design direction
- Lock UX skeleton and design principles before engineering

### 3. PRD / UX / Story Breakdown

Use BMAD-style decomposition:

- Product brief
- UX spec
- Architecture notes
- Epics
- Stories
- Acceptance criteria
- Non-goals

Keep stories small enough for an agent to implement and review.

### 4. Harness Setup

Create or update the project harness:

- `AGENTS.md` for project map and rules
- `specs/` for product, UX, architecture
- `stories/` for implementable work
- `acceptance/` for UAT and UI checks
- `scripts/check-*` for repeatable verification
- `reports/` for acceptance evidence

Use `references/stage-gates.md` for required gates.

### 5. Implementation Loop

Use Superpowers/Harness logic:

1. Implementer agent builds one story.
2. Reviewer agent checks spec compliance and code quality.
3. Fixer agent resolves important findings.
4. Design QA checks screenshots and interaction quality.
5. UAT checks the user path.
6. Continue until acceptance criteria pass or a blocker requires user decision.

The implementer must not be the final judge of its own work.

### 6. UAT And Deployment Preview

Run relevant checks:

- Build
- Unit/integration tests if present
- Core flow tests
- Screenshot review
- Desktop/mobile pass
- Environment variable sanity
- Preview server or deploy URL
- Known issue list

### 7. Acceptance Package

Use `assets/acceptance-package.template.md` for the final handoff. It must include:

- Product goal
- Selected design direction
- Core user path
- What shipped
- Evidence: commands, screenshots, preview URL
- Known issues
- Recommended Level 1-3 polish
- Any Level 4 decisions requiring user approval
- Next recommendation

### 8. Retro

After the user has tried or shown the MVP, run a light retro:

- Did the founder still want to use/show it?
- Was the demo moment real?
- Did anyone understand it quickly?
- Did anyone ask to try it with their own material?
- Continue, pivot, pause, or kill?

## Autonomy Rules

- Continue without asking when the decision is local and reversible.
- Ask before changing product structure, core UX, pricing model, data retention, privacy posture, or provider cost assumptions.
- Prefer small, reviewable steps over a giant rewrite.
- Produce evidence before declaring completion.
- If the user says "go do it while I am away", run until blocked, finished, or acceptance package is ready.

## Output Contract

For planning:

```text
当前模式:
推荐路径:
需要你确认的点:
AI 可以自动完成的部分:
验收包会包含:
```

For completion:

```text
结论:
预览地址:
通过的检查:
截图/证据:
已知问题:
建议小改:
需要你判断:
```

## Do Not

- Do not treat AI-generated preference as market proof.
- Do not begin full engineering before a product promise and MVP scope exist.
- Do not let UI exploration endlessly reset product structure.
- Do not hide failed checks behind optimistic summaries.
- Do not require the user to micromanage implementation details.
