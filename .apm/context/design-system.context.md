# Tailspin Toys Design System Context (Dark Mode, Tailwind-first)

This document is intended to be added as **context** for Copilot when generating or reviewing UI changes in:
- [client/src/pages](client/src/pages)
- [client/src/components](client/src/components)
- [client/src/layouts](client/src/layouts)
- [client/src/styles/global.css](client/src/styles/global.css)

> **Principle:** Prefer Tailwind utility classes; use global CSS sparingly. Maintain dark mode, modern feel, and rounded corners.

---

## 1) Brand Guidelines

### 1.1 Brand Personality
- **Developer-themed**, modern, clean, confident
- Clear hierarchy and high signal-to-noise
- Friendly but not playful; avoid gimmicky visuals

### 1.2 Voice & Tone (UI Copy)
- Short, direct labels
- Helper text explains *why* or *format*, not marketing language
- Errors are actionable (“Select a category” > “Invalid input”)

### 1.3 Visual Motifs
- “Console/devops” flavor can appear subtly (monospace for small metadata, code-like pills), but **must not reduce readability**.

---

## 2) Core UI Principles

1. **Accessibility-first**: keyboard, focus, contrast, semantics.
2. **State-complete UI**: loading/error/empty/success always defined.
3. **Consistency > novelty**: shared patterns for cards, buttons, forms.
4. **Progressive disclosure**: show essentials first; advanced options later.
5. **Performance-aware**: hydrate only what needs interactivity.

---

## 3) Design Tokens (Tailwind-aligned)

These are **design intent tokens**. Implement using Tailwind classes and theme configuration as appropriate.

### 3.1 Color Tokens (Dark Theme)
- `bg.canvas`: near-black base surface (page background)
- `bg.surface`: elevated surface (cards/panels)
- `bg.surface2`: deeper elevation (nested panels, input backgrounds)
- `border.subtle`: low-contrast border for separation
- `text.primary`: main text
- `text.muted`: secondary text
- `text.inverse`: text on strong accents
- `accent.primary`: primary brand/action color
- `accent.success`: success state
- `accent.warning`: warning state
- `accent.danger`: destructive/error state
- `focus.ring`: focus ring color

**Contrast rule:** For body text, target at least WCAG AA contrast (practically: ensure `text.primary` is clearly readable on all surfaces).

### 3.2 Typography
- Base font: system sans (default)
- Optional monospace: for IDs, small metadata, code-like labels (use sparingly)
- Hierarchy:
  - Page title: prominent, clear
  - Section heading: distinct but smaller
  - Helper text: smaller and muted, never too low-contrast

### 3.3 Spacing Scale (Consistency Rule)
Use a consistent spacing scale (Tailwind `space-*`, `p-*`, `gap-*`). Prefer:
- Dense: `2–3`
- Standard: `4–6`
- Spacious sections: `8–12`

Avoid arbitrary pixel values unless there’s a strong reason.

### 3.4 Radius (Rounded Corners)
- Cards/panels: consistent rounding
- Inputs/buttons: consistent rounding
- Avoid mixing many different radii in one view

### 3.5 Shadows / Elevation
- Prefer subtle elevation (or borders) over heavy shadows in dark mode.
- Use elevation to clarify hierarchy (page < card < modal).

---

## 4) Component Standards

### 4.1 Buttons
- Types:
  - Primary: strongest emphasis
  - Secondary: outline or low-emphasis solid
  - Ghost: minimal emphasis (links/actions inside cards)
  - Danger: destructive actions
- Must have:
  - hover state
  - focus-visible ring
  - disabled style
  - loading state (spinner or label change) for async actions

### 4.2 Inputs
- Must have:
  - Label
  - Optional helper text
  - Error message region
  - Focus ring
  - `aria-invalid` and `aria-describedby` when errors exist

### 4.3 Cards / Panels
- Use cards to group content (game list items, details, forms).
- Card header: title + optional actions aligned consistently.
- Card body: avoid dense text; use clear spacing.

### 4.4 Lists & Tables
- Ensure scanability:
  - consistent row spacing
  - zebra/hover optional but subtle
  - clear empty state

### 4.5 Modals / Dialogs (If used)
- Trap focus, close on Escape, explicit close button.
- Confirm destructive operations.

---

## 5) Quality Standards (Definition of Done for UI)

### 5.1 Interaction States (Required)
For any interactive element:
- default
- hover
- focus-visible
- active (where meaningful)
- disabled
- loading (if async)

### 5.2 Content Clarity
- Labels match domain objects: “Game”, “Publisher”, “Category”
- No ambiguous CTAs (“Submit” is worse than “Save game”)

### 5.3 Accessibility (Required)
- Keyboard-only usable end-to-end
- Screen reader naming correct
- Error handling perceivable and helpful
- Touch targets sized appropriately

### 5.4 Testability (Required for important flows)
- Add `data-testid` for:
  - form root
  - each field
  - submit button
  - form-level error
  - success confirmation

---

## 6) Review Process (How Changes Get Approved)

### 6.1 Pre-Review Self Check
- Run through:
  - keyboard navigation
  - focus visibility
  - error state behavior
  - mobile layout quick pass

### 6.2 Design Review Checklist (Reviewer)
- Hierarchy and spacing consistent?
- Dark mode readability?
- States complete?
- a11y basics met?
- Consistent button/input patterns?

### 6.3 Post-Review Verification
- Verify E2E selectors stable (Playwright-friendly)
- Confirm no regressions on key pages like:
  - [client/src/pages/index.astro](client/src/pages/index.astro)
  - [client/src/pages/game/[id].astro](client/src/pages/game/[id].astro)

---

## 7) Anti-Patterns (Avoid)
- Color-only error indicators
- Hover-only essential UI
- Unlabeled icon buttons
- Mixed radii/spacing that breaks visual rhythm
- Client-side hydration for static content
- Missing loading/error/empty states