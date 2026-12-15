# DPA pilot kit: three weeks, one screen, three numbers

This is how a team tries DPA without committing to it. We estimate it costs the team 12 to 16 hours over three weeks. All hours in this kit are estimates; each pilot records the real ones in the measurement sheet. At the end you have one shipped screen, a before-and-after comparison, and enough information to decide.

## What you need

- One real screen or component that is designed and approved but not yet built (or due for a rebuild).
- A designer who owns it and is willing to drive the build.
- An engineer who will review the spec and the pull request and run the gates (about 4 hours total).
- Access to an AI coding agent your organization already allows (Claude Code, Cursor, Copilot or similar). DPA is agent-agnostic.
- A baseline: the last three comparable screens your team shipped, with approval date, merge date, and whatever accessibility findings were recorded. If no accessibility findings were recorded, run axe-core on those screens once now.

## Week 0 (before the pilot): baseline and choice

- Fill in the **Baseline** section of `pilot/measurement-sheet.md` for the last three screens.
- Choose the pilot screen. Medium complexity is best: a form, a settings page, a list with filters. Not the login page, not the hardest thing you own.
- Fill in `pilot/pilot-plan-template.md` (half a page): who, which screen, dates, who signs off.

## Week 1: ready and specify

- Stage 1 (design readiness): annotate the design. Half a day.
- Stage 2 (handoff spec): designer drafts, engineer reviews. Two hours plus one hour.
- Drop `template/` into a branch of your repository (or a sandbox repo if your main repo is locked down) and get the gates running on an empty component. Two hours of engineer time; the DPA author will do this with you on a call if you want.

## Week 2: build

- Stage 3: designer drives the agent to build the screen against the spec. Two to six hours over the week.
- Stage 4: gates run on the pull request; engineer reviews; designer does keyboard and screen-reader QA.
- Record every gate failure and review round in the measurement sheet as it happens.

## Week 3: merge, measure, decide

- Merge (to production or to a staging branch; say which in the sheet).
- Fill in the **Pilot** section of the measurement sheet. Compare with baseline.
- 30-minute retrospective: what the designer could not do alone, what the engineer had to fix, what the gates caught.
- Decide: stop, run two more screens, or adopt.

## Sharing the result (optional)

If you are willing, send the DPA author the completed measurement sheet and a short note. Results are listed in `ROADMAP.md` with your organization named only with your written permission.

## Ground rules

- The pilot is free. The DPA author gets no access to your code or data unless you choose to share screenshots of the gates output or the measurement sheet.
- Nothing from the pilot is published without your written permission.
- If the pilot screen contains personal data, use test data in the preview and stories.
