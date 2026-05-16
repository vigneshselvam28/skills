---
name: design-system
description: Build and maintain a consistent component library and design tokens. Use when starting a new UI project, standardizing components across an app, or preventing design fragmentation.
---

# Design System

## Overview

A design system prevents "every component is designed differently" sprawl. Tokens (colors, typography, spacing) are reusable primitives. Components are the building blocks. Consistency emerges from both.

## When to Use

- Starting a new frontend project (establish system from day 1)
- Onboarding new designers or developers
- Standardizing components across an existing app
- Scaling UI (more pages = more need for consistency)

## When NOT to Use

- For single-page prototypes (over-engineering)
- For fixed, unchanging UI (no evolution = no system needed)

## Token Hierarchy

**Level 1: Design Tokens** (primitive values)
```css
/* Colors */
--color-blue-50: #eff6ff
--color-blue-500: #3b82f6
--color-blue-900: #1e3a8a

/* Typography */
--font-family-sans: -apple-system, BlinkMacSystemFont, "Segoe UI"
--font-size-sm: 0.875rem
--font-size-base: 1rem

/* Spacing */
--space-1: 0.25rem
--space-2: 0.5rem
--space-4: 1rem
```

**Level 2: Semantic Tokens** (intent-based naming)
```css
/* Semantics: what role does this color play? */
--color-primary: var(--color-blue-500)
--color-secondary: var(--color-gray-500)
--color-danger: var(--color-red-500)
--color-success: var(--color-green-500)

--font-heading: var(--font-family-sans), var(--font-size-lg), var(--font-weight-bold)
--font-body: var(--font-family-sans), var(--font-size-base), var(--font-weight-normal)

--space-padding-sm: var(--space-2)
--space-padding-md: var(--space-4)
```

**Level 3: Component Tokens** (component-scoped)
```css
--button-padding: var(--space-padding-md)
--button-font: var(--font-heading)
--button-bg-primary: var(--color-primary)
--button-bg-hover: var(--color-blue-600)
```

## Component Library

```typescript
// Button.tsx — uses tokens, not hardcoded styles
import styles from './Button.module.css'

export function Button({ variant = 'primary', children, ...props }) {
  return (
    <button 
      className={styles.button}
      data-variant={variant}
      {...props}
    >
      {children}
    </button>
  )
}
```

```css
/* Button.module.css — all styles reference tokens */
.button {
  padding: var(--button-padding);
  font: var(--button-font);
  background: var(--button-bg-primary);
  border: none;
  border-radius: var(--space-border-radius-md);
  cursor: pointer;
}

.button:hover {
  background: var(--button-bg-hover);
}

.button[data-variant="secondary"] {
  background: var(--color-secondary);
}
```

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Just hardcode styles, refactor later" | Refactoring never happens | Use tokens from day 1 |
| "Each component defines its own colors" | Breaks consistency | All colors come from tokens |
| "Documentation is optional" | System is useless if no one knows how to use it | Document tokens, component API, examples |
| "We don't need a system, just use a library" | Third-party components don't fit your brand | Build design system on top of third-party components |

## Red Flags

- **50+ distinct colors in codebase**
  - Sign: tokens not being used
  - Fix: extract colors to tokens, refactor components

- **Button implemented 3+ different ways**
  - Sign: no shared component
  - Fix: create one Button, use everywhere

- **Design system docs out of date**
  - Sign: next dev won't know how to use system
  - Fix: keep docs in sync (or rebuild if too outdated)

- **Hardcoded spacing (padding: 16px)**
  - Sign: tokens not being used
  - Fix: refactor to token-based (padding: var(--space-4))

## Verification

Before shipping design system:
- [ ] All colors use tokens (no #fff, #000, etc. in components)
- [ ] Component library documented (props, examples, variants)
- [ ] Token naming is consistent and intuitive
- [ ] At least 3 components reused across 5+ pages
- [ ] Design changes propagate (edit token, all components update)
- [ ] New contributor can build a component without guidance
