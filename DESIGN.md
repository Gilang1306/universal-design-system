# Universal Design Specification

This document defines the shared design language and working rules for products using this repository.

## 1. Design intent

Create interfaces that are clear, predictable, inclusive, responsive, and efficient. Visual novelty must never reduce usability, accessibility, or task completion.

## 2. Token hierarchy

1. **Primitive tokens** describe raw values such as color scales, spacing, and type sizes.
2. **Semantic tokens** describe intent such as surface, text, border, and action.
3. **Component tokens** may be introduced only when a component needs a justified, reusable distinction.
4. **Platform adapters** translate tokens into CSS, Tailwind, React Native, or native Android resources.

Prefer semantic tokens in product UI. Use primitive tokens when defining themes or extending the system.

## 3. Layout and responsiveness

- Design mobile-first, then enhance for larger viewports.
- Use content-driven widths and consistent spacing.
- Avoid fixed heights for content containers unless the interaction requires them.
- Keep primary actions visible and unambiguous.
- Define responsive behavior by available space, not by device marketing names.

## 4. Typography

- Use a clear hierarchy with a small, consistent type scale.
- Prefer readable line lengths and adequate line height.
- Do not communicate meaning through font weight or color alone.
- Allow text resizing and localization without clipping.

## 5. Color and contrast

- Use semantic color roles rather than hard-coded colors in components.
- Maintain readable contrast for text, controls, and focus indicators.
- Never use color as the only signal for status or validation.
- Themes may change appearance but must preserve semantic meaning.

## 6. Components

- Components should have a clear purpose, predictable states, and documented behavior.
- Include default, hover, focus-visible, pressed, disabled, loading, and error states where relevant.
- Prefer composition over large components with many unrelated options.
- Document keyboard and assistive-technology behavior.

## 7. Accessibility baseline

Target WCAG 2.2 AA where applicable. Provide keyboard access, visible focus, meaningful labels, sufficient contrast, and reduced-motion alternatives.

## 8. AI-assisted workflow

1. Read this document and the relevant tokens before generating UI.
2. Clarify product goals, users, content, and primary tasks.
3. Generate a design proposal using the system's tokens and patterns.
4. Review hierarchy, responsiveness, accessibility, and edge states.
5. Obtain human approval before implementation or repository changes.
6. Validate generated code against the same design specification.

## 9. Product-specific branding

A product may define its own brand theme without changing the shared foundations. Keep brand overrides under `themes/brand/<product>/` and map them to semantic roles.

## 10. Change policy

Changes to token names or semantic meaning are breaking changes and must be documented. Prefer additive changes, preserve compatibility, and update adapters and examples together.
