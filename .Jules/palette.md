## 2026-07-22 - [Optimizing Footer Social Links for Accessibility and DOM Stability]
**Learning:**
1. Lazy-rendering minor/static UI components (like footer social icons) using Framer Motion's `useInView` introduces unnecessary layout shift and can block rendering entirely under custom smooth scroll libraries (like Lenis) or automated web accessibility crawlers.
2. Nesting interactive elements (like placing a `<Button>` inside a `<Link>` or vice versa) violates HTML specs and causes screen reader announcement duplication if `aria-label` is applied to both levels. Using standard `<a>` anchors with robust Tailwind classes matches the design tokens perfectly while maintaining full accessibility and 100% markup validity.

**Action:** Avoid lazy-rendering minor layout components with `useInView`. Prefer standard HTML elements (`<a>` with `aria-label`) over complex React element cloning hooks for external links, ensuring immediate render, zero layout shift, and clean keyboard focus accessibility.
