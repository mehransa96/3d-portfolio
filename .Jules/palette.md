# Palette's UX Journal

## 2025-02-19 - Component Pattern: Nested Interactive Elements (button-in-link)
**Learning:** When building modern web applications, nesting interactive elements (such as placing a `<Button>` component inside a Next.js `<Link>` component) creates severe HTML structure invalidations, dual focus-ring highlights, redundant/broken keyboard tab stops, and confusing context readouts for screen readers. Using standard interactive component wrappers can accidentally lead to this anti-pattern.
**Action:** Always utilize the Radix UI/Shadcn `asChild` pattern on the `<Button>` component when wrapping a Next.js `<Link>` (or vice-versa). This instructs the button component to forward its styles and behavior to its direct child element, rendering as a single clean semantic `<a>` link instead of nesting `<button>` within `<a>`.
