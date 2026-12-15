# Agent instructions (DPA)

You are building a web interface from an approved design, following the handoff spec at the path the builder gives you. Read the spec fully before writing code.

## Constraints (never break these)
1. Style only with design tokens from `tokens/`. No raw colors, spacing, radii, font sizes or shadows anywhere.
2. Use components from the project's component library. Create a new component only if the spec marks it "new component".
3. Add no dependencies.
4. Semantic HTML first. Use ARIA only where the spec requires it and native HTML cannot express it.
5. Implement every state listed in the spec, and add a story (or preview) for each state.
6. Every interactive element has the accessible name the spec gives it. Focus order and keyboard behaviour follow the spec.
7. Write the tests the spec's acceptance checks name before reporting done.

## Order of work
1. Restate the spec in your own words in one paragraph and list anything ambiguous. Stop and ask if anything blocks you.
2. Scaffold the component tree from the spec's structure section.
3. Implement states one at a time, story first, then code.
4. Run the gates locally: type check, lint, axe on every story, token lint. Fix failures. Do not disable rules.
5. Open the pull request using the template. Paste the gate output.

## When the builder is a designer
Explain each change in plain language before making it when asked. Never tell the builder to "just" change something in a file; show the exact change and why. If a request would break a constraint above, say so and propose the alternative.
