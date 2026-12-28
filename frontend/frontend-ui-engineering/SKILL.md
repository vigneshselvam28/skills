---
name: frontend-ui-engineering
description: Builds production UI with design tokens, a shared component library, simple state, WCAG 2.1 AA accessibility, responsive breakpoints, and loading, empty and error states. Use when building or changing user-facing UI, components or design tokens. Not for backend-only work.
---

# Frontend UI Engineering

Build UI that uses the project's design system and passes accessibility checks. Avoid the generic AI look.

## 1. Tokens First

Three levels. Components consume levels 2 and 3 only.

1. Primitive: `--color-blue-500`, `--space-4`, `--font-size-base`.
2. Semantic: `--color-primary`, `--color-danger`, `--space-padding-md`.
3. Component: `--button-bg-primary`, `--button-padding`.

Rules:
- No raw hex (`#fff`, `#000`) or pixel values off the spacing scale in components. `13px` and `2.3rem` are wrong. Use the project's scale (0.25rem steps unless the project differs).
- Use semantic names such as `text-primary`, `bg-surface`, `border-default` when the project defines them.
- Changing a token must change every component that uses it. Check this when you add a token.
- Document each shared component: props, variants, one example.

## 2. Component Structure

1. Colocate: `Component/Component.tsx`, `Component.test.tsx`, optional `Component.stories.tsx`, `use-component.ts` for complex state, `types.ts` if needed.
2. Compose, do not configure. Prefer `<Card><CardHeader><CardTitle>` over `<Card title= headerVariant=>`.
3. Split data from presentation. The container handles loading, error and empty states. The presentation component only renders props.
4. A component over 200 lines gets split.
5. One shared `Button` used everywhere. Do not redefine it per page.
6. Build on a third-party component library if the project uses one, and wrap it in your own components that apply the tokens.

## 3. State: Use the Simplest That Works

1. Local `useState` for one component.
2. Lift state when 2-3 siblings share it.
3. Context for theme, auth and locale (read often, written rarely).
4. URL `searchParams` for filters, pagination and shareable UI state.
5. Server-state library (React Query, SWR) for remote data.
6. Global store (Zustand, Redux) only for complex shared client state.

Prop drilling deeper than 3 levels: add context or restructure.

## 4. Avoid the AI Look

- Use the project's palette. No purple or indigo by default.
- Flat or subtle gradients only, matching the system.
- Radii from the system, not `rounded-2xl` everywhere.
- Shadows only if the design system specifies them.
- No generic hero sections or uniform stock card grids where information priority matters.
- Use realistic copy with long strings, so wrapping and overflow show up during build.

## 5. Accessibility (WCAG 2.1 AA)

- Use `<button>` for actions. A `<div>` with `role="button"` needs `tabIndex={0}`, Enter and Space handlers, and still is not as good.
- Icon-only buttons get `aria-label`. Inputs get `<label htmlFor>` or `aria-label`.
- Dialogs: move focus into the dialog on open and trap it while open.
- Contrast: 4.5:1 for normal text, 3:1 for large text.
- Never signal state with color alone. Add text or an icon.
- One `h1` per page. Do not skip heading levels. Do not style non-headings as headings.
- Tab through every page to confirm keyboard reach.
- Zero axe-core or Lighthouse accessibility warnings.

## 6. Four States for Every View

1. Loading: skeleton with `aria-busy="true"` and `aria-label`. Use spinners only for small controls, not for page content.
2. Empty: a message, plus the next action (for example a create button). Use `role="status"`.
3. Error: a message and a retry action.
4. Data.

Optimistic updates: cancel in-flight queries, snapshot the previous cache value, apply the change, restore the snapshot in `onError`.

## 7. Responsive

Design mobile first, then widen. Test at 320, 768, 1024 and 1440 px. Keep one column at 320 px.

## Red Flags

- Components over 200 lines.
- Inline styles or arbitrary pixel values.
- Missing loading, error or empty state.
- Color as the only state indicator.
- No keyboard test.
- 50 or more distinct colors in the codebase: tokens are not being used. Extract them.
- A button built 3 or more different ways: consolidate into one component.
- Design docs out of date with the components.

## Finish Check

- [ ] Renders with no console errors.
- [ ] Every interactive element reachable by Tab.
- [ ] Checked at 320, 768, 1024 and 1440 px.
- [ ] Loading, error and empty states all handled.
- [ ] Only token values used; no raw hex or off-scale spacing.
- [ ] axe-core or Lighthouse clean.
- [ ] Shared component docs updated (props, variants, example).
- [ ] Before calling the design system done: at least 3 components reused across 5 or more pages.
