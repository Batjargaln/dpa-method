# The DPA method

**Goal.** A designer or a front-end engineer takes an approved design and produces a production web interface that passes WCAG 2.1 AA checks and code review, with an AI coding agent doing the typing and a fixed set of gates doing the judging.

**Why it works.** Most design-to-code failures are not coding failures. They are missing information (what is this element, what are its states, what happens on focus) and missing checks (nobody ran an accessibility scan before review). DPA moves the information upstream into the design and the spec, and moves the checks into automation that runs before a human looks at the code. The AI agent is then working inside a box small enough to be reliable.

**About the time figures.** Every time figure in this document is an estimate. The pilots exist to measure the real numbers, and the measurement sheet records them.

**What it is not.** It does not replace engineers. It removes the pixel-translation step. Engineers spend their time on architecture, data, performance and the hard interactions; designers ship the interface they designed.

---

## Stage 1 — Design readiness

The design is ready when all of the following are true:

- [ ] It is approved by whoever approves designs in your organization (recorded: date and approver).
- [ ] Every color, spacing, radius, type style and shadow references a **design token**, not a raw value.
- [ ] Every component maps to an existing component in the organization's library, or is explicitly marked "new component".
- [ ] **Accessibility intent is annotated**: accessible name for every interactive element, heading levels, landmark regions, focus order, keyboard behaviour, and every state (hover, focus, active, disabled, error, loading, empty).
- [ ] Content is final or marked as placeholder with a content owner.

Output: an approved design file plus an annotation layer. Estimated time: about half a day for a screen that is already designed.

## Stage 2 — Handoff spec

A **handoff spec** is a short structured document (Markdown or YAML, see `template/agent/handoff-spec.example.md`) that the AI agent and the reviewer both read. It contains:

1. **Scope**: the screen or component, link to the design, approver and date.
2. **Structure**: landmarks, heading outline, component tree.
3. **Tokens used**: list by name. Anything not on the list is a defect.
4. **States and behaviour**: every state from Stage 1, keyboard interactions, focus management.
5. **Accessibility requirements**: WCAG 2.1 AA success criteria that apply, accessible names, ARIA only where native HTML cannot do it.
6. **Content**: strings, with language and any plural or date formats.
7. **Acceptance checks**: the exact automated and manual checks that will run (Stage 4).

Who writes it: the designer, with an engineer reviewing the first few. The aim is that after two or three screens designers write them alone. Estimated time: one to two hours per screen.

## Stage 3 — AI-assisted build

The builder (designer or engineer) opens a branch and drives an AI coding agent with the repository's agent instructions (`template/agent/AGENTS.md`) and the handoff spec. The instructions fix the constraints:

- Use the organization's component library and tokens only. No raw values, no new dependencies, no new components unless the spec says "new component".
- Semantic HTML first; ARIA only when the spec calls for it.
- Every state in the spec exists in the code and in the story or preview.
- Tests the spec names are written before the agent reports done.
- The agent runs the gates locally and fixes failures before opening the pull request.

The builder's job is to read the output, run it, compare it with the design, and send the agent back with precise corrections. The builder never edits what they do not understand; they ask the agent to explain or they ask an engineer.

Estimated time: for a typical screen, two to six hours of builder time including corrections.

## Stage 4 — Gates

Automated gates run in CI on every pull request (`template/.github/workflows/dpa-gates.yml`):

| Gate | Tool (reference implementation) | Fails when |
|---|---|---|
| Types | TypeScript strict | any type error |
| Lint | ESLint with `jsx-a11y` | any accessibility rule error |
| Accessibility scan | axe-core via Playwright, on every state in the spec | any critical or serious violation |
| Visual diff | Storybook or Playwright screenshots vs. design export | diff above the agreed threshold |
| Tokens | token lint (no raw color/spacing values) | any raw value |

Human gates:

- **Code review** against `template/review-checklist.md`. The reviewer checks structure, states, accessibility intent and that the code is understandable, not pixel fidelity.
- **Designer QA**: the designer walks the built screen with keyboard only, then with a screen reader for the key flow, and compares it with the design.

A pull request merges only when every automated gate is green and both human gates are signed.

## Stage 5 — Merge and measure

For every screen or component shipped with DPA, record in the measurement sheet (`pilot/measurement-sheet.md`):

1. **WCAG failures at review**: axe critical + serious count on the first pull request, plus manual findings.
2. **Design-to-merge time**: calendar days from design approval (Stage 1) to merge.
3. **Builder role**: designer or engineer; review rounds needed.

Compare with the same three numbers for the team's last three screens built the old way (the baseline). That comparison is the result. Publish it internally; share it with the DPA project if you are willing (see `PILOT-KIT.md`).

---

## Roles

| Role | Does | Does not |
|---|---|---|
| Designer | Stages 1, 2, 3 (builds), 4 (designer QA) | merge without review |
| Engineer | reviews specs early on, Stage 4 code review, owns the gates and the component library | re-implement designs by hand |
| AI coding agent | Stage 3 typing, local gate runs, explanations on request | decide structure, add dependencies, skip gates |

## Adopting DPA in an existing team

1. Run the pilot (`PILOT-KIT.md`) on one real screen.
2. If the numbers improve, add the gates to the main repository and make the handoff spec part of the design definition of done.
3. Suggested: train designers in pairs on the next five screens, then let them run alone.
4. Keep measuring. The three numbers are the method's health check.

## Prior art

DPA combines practices that exist separately: design tokens (W3C Design Tokens Community Group format), accessibility annotation kits, automated accessibility testing (axe-core), and agent-instruction files for AI coding tools. What DPA adds is the fixed sequence, the handoff spec as the contract between design and the agent, gates that run before review, and a measurement protocol so that the effect can be compared across teams.
