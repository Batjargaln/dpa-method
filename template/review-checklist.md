# DPA review checklist

## Code review (engineer)
- [ ] Pull request links the handoff spec; the code's structure matches the spec's structure section.
- [ ] Every state in the spec has a story/preview and is implemented.
- [ ] Only tokens; only library components; no new dependencies.
- [ ] Semantic elements used; ARIA only where the spec calls for it.
- [ ] Accessible names match the spec. Focus management matches the spec.
- [ ] Tests named in the acceptance checks exist and pass.
- [ ] All automated gates green; no rule disabled or threshold changed.
- [ ] The code is understandable to the person who built it (ask them to explain one part).

## Designer QA (designer)
- [ ] Keyboard-only: every control reachable and operable; focus visible; order sensible.
- [ ] Screen reader (NVDA, VoiceOver or Orca): names, roles and states announced for the key flow.
- [ ] Visual: matches design at desktop and mobile breakpoints; all states look as designed.
- [ ] Content matches the content file; no placeholder text.
