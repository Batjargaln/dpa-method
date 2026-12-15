# Handoff spec: Notification settings form

**Scope.** Settings > Notifications page, desktop and mobile. Design: <link>. Approved by <name> on <date>.

**Structure.**
- `main` landmark with `h1` "Notification settings"
- `form` with three fieldsets: Email, Push, Digest
- Each fieldset: `legend`, 2–4 toggles with labels and help text
- Sticky footer: Cancel (secondary button), Save changes (primary button)

**Tokens used.** color.bg.surface, color.text.primary, color.text.secondary, color.border.default, color.accent.primary, space.2, space.3, space.4, radius.md, type.heading.lg, type.body.md, type.body.sm.

**States.** default · dirty (Save enabled) · saving (Save shows spinner, form disabled) · saved (toast "Saved", 5 s) · error (inline alert above footer, focus moves to it) · loading (skeleton for fieldsets).

**Keyboard and focus.** Tab order follows DOM. Toggles: Space toggles. On Save success, focus stays on Save; toast is `role="status"`. On error, focus moves to the alert (`role="alert"`).

**Accessibility requirements.** WCAG 2.1 AA: 1.3.1 (fieldset/legend), 1.4.3 (contrast via tokens), 2.1.1 (keyboard), 2.4.3 (focus order), 2.4.7 (visible focus), 3.3.1 (error identification), 4.1.2 (name, role, value for toggles: use `<button role="switch" aria-checked>` from the library's Switch). No `div` click handlers.

**Content.** Strings in `content/notifications.en.json`. Help text sentences end with a period. Digest frequency uses "Daily", "Weekly", "Off".

**Acceptance checks.**
- axe-core: zero critical/serious on every story.
- Unit: Save disabled until dirty; error state moves focus to alert.
- Visual diff against design export within 0.5%.
- Manual: keyboard-only walk by designer; screen reader announces each toggle's name and state.
