# Design-to-Production with AI (DPA)

**Designers ship production web interfaces without a handoff. Engineers stop translating pixels.**

DPA is a method and a pipeline template for AI-assisted design-to-production work. It lets product designers and front-end engineers turn approved designs into production web interfaces that pass WCAG 2.1 AA checks and code review, and it measures the effect at each organization that adopts it.

It is not a tool you install. It is a way of working, written down so another team can run it, plus the configuration files that enforce it.

## Who it is for

- Product and UX design teams that own a design system in Figma (or Penpot) and want to ship what they design.
- Front-end teams that spend most of their time re-implementing designs by hand.
- Public bodies, universities and nonprofits with accessibility obligations and small engineering teams.

## What is in this repository

| Path | What it is |
|---|---|
| [METHOD.md](METHOD.md) | The method: five stages from approved design to merged, measured code. |
| [PILOT-KIT.md](PILOT-KIT.md) | How to run a three-week pilot on one real screen and measure the result. |
| [pilot/](pilot/) | Pilot plan template and the measurement sheet. |
| [template/](template/) | The pipeline template: agent instructions, token schema, accessibility and review gates, CI workflow, pull-request template. |
| [examples/](examples/) | Worked example (in progress). |
| [ROADMAP.md](ROADMAP.md) | Dated milestones and progress. |
| [docs/distribution.md](docs/distribution.md) | How the method reaches organizations. |

## The short version

1. **Design readiness.** The design is approved, uses tokens only, and carries its accessibility intent (names, roles, focus order, states) as annotations.
2. **Handoff spec.** A structured, machine-readable description of the component or screen: tokens, states, content, accessibility requirements, acceptance checks.
3. **AI-assisted build.** A designer or engineer drives an AI coding agent under fixed constraints: tokens only, semantic HTML first, the organization's component library, no new dependencies.
4. **Gates.** Automated: type check, lint with accessibility rules, axe-core on every state, visual diff against the design. Human: a code review checklist and a designer QA pass.
5. **Merge and measure.** Three numbers per screen: WCAG failures found at review, design-to-merge time, who shipped it.

## Measured outcomes

Every adopting team records the same three numbers before and after (see [pilot/measurement-sheet.md](pilot/measurement-sheet.md)):

- WCAG 2.1 AA failures found at review (axe-core critical + serious, plus manual checks)
- Design-to-merge time (calendar days from design approval to merged pull request)
- Share of screens or components shipped by designers

Results from pilots are listed in [ROADMAP.md](ROADMAP.md) as they are reported, with the organization's permission.

## Run a pilot

Three weeks, one real screen, three numbers, free. Read [PILOT-KIT.md](PILOT-KIT.md), then open a [pilot request](../../issues/new?template=pilot-request.yml). If you would rather not post publicly, say so in the request and the conversation moves to email.

## Status

Version 0.1 (December 2026): method and pilot kit published; pipeline template in draft; first pilot invitations being prepared. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE). This repository contains only generic patterns developed on the author's own time. It contains no code, designs or data from any employer or client.

## Author

Batjargal Narantuya, front-end engineer (seven years; design systems, large-scale configurators, design-to-code workflows). Issues and pull requests welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).
