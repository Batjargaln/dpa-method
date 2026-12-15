# DPA pipeline template

Drop this folder's contents into a branch of your repository. Everything here is a reference implementation for a React + TypeScript project with Storybook; the method does not depend on that stack, and each file says what to change for another one.

| File | Purpose | Status |
|---|---|---|
| `agent/AGENTS.md` | Instructions the AI coding agent reads every session: constraints, order of work, gates to run | draft v0.1 |
| `agent/handoff-spec.example.md` | A filled-in handoff spec for a settings form | draft v0.1 |
| `tokens/tokens.schema.json` | Minimal token file shape (W3C Design Tokens CG format subset) | draft v0.1 |
| `review-checklist.md` | Human code-review and designer-QA checklist | draft v0.1 |
| `PULL_REQUEST_TEMPLATE.md` | PR body that forces the spec link, states list and gate results | draft v0.1 |
| `.github/workflows/dpa-gates.yml` | CI: types, lint (jsx-a11y), axe-core via Playwright on each story/state, token lint | draft v0.1, not yet run end to end; the `scripts/token-lint.mjs` it calls is not included yet and ships with v0.2 |

"Draft" means written but not yet exercised in a pilot. The first pilots will harden these files; see `../ROADMAP.md`.
