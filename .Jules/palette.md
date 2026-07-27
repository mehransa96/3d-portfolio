# Palette's Journal - Critical UX & Accessibility Learnings

## 2025-03-05 - Form Error Accessibility with shadcn Custom Components
**Learning:** Even when custom/wrapper components (like `<Input>` or `<Textarea>`) extend default HTML element attributes and pass down props successfully via `{...props}`, we still need to explicitly connect validation error states and helper texts to the fields. For screen reader accessibility, adding `aria-invalid={!!error}`, matching `aria-describedby` dynamically, and placing `role="alert"` on the error text itself are vital for direct and real-time screen reader announcements.
**Action:** Always inspect custom components for proper standard attribute inheritance and ensure that forms dynamically link input fields with their corresponding errors and description/helper labels.
