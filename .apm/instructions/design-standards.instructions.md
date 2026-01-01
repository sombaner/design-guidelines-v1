---
title: UI Design Instructions (Build / Update UI)
---

## Prompt: UI Design Instructions (Tailspin Toys)

You are updating the Tailspin Toys UI (Astro + Svelte + Tailwind).

**Context to follow:**
- Use dark mode, modern controls, rounded corners (see `.github/instructions/ui.instructions.md`)
- Follow the design system context in `.github/agents/design-system.context.md`
- Respect existing layout patterns in `client/src/layouts/Layout.astro`

### Task
Implement the following UI change:

- Page/component(s):
- Goal (user-visible outcome):
- Constraints (must/avoid):
- States required (loading/empty/error/success):
- Test hooks needed (`data-testid` targets):

### Output requirements
- Provide:
  1) Proposed component structure (Astro vs Svelte responsibilities)
  2) Tailwind styling approach (card/layout/input/button)
  3) Accessibility considerations (labels, focus, errors)
  4) Minimal hydration plan
  5) Suggested `data-testid` list

### Guardrails
- Don’t introduce new visual patterns if an existing one fits.
- Don’t hide critical actions behind hover-only UI.
- Don’t omit error/empty/loading states.