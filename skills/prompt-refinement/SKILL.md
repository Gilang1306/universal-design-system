---
name: prompt-refinement
description: Convert rough UI requests into precise, platform-aware prompts for design-generation tools such as Google Stitch. Use when a user asks to improve, structure, or prepare a UI generation prompt.
---

# UI Prompt Refinement

Transform the user's intent into a clear generation prompt without changing the requested product behavior.

## Process

1. Read the design brief if one exists.
2. Read `DESIGN.md` and the relevant theme/token files.
3. Identify the target device, viewport, screen purpose, user, and primary action.
4. Specify information hierarchy, layout regions, components, content density, and interaction states.
5. Include visual direction only when supported by the design system or user preference.
6. Include responsive and accessibility constraints.
7. State what must not change: required fields, labels, workflows, and business rules.

## Prompt structure

- Product and screen context
- Target platform and viewport
- User and primary task
- Layout and hierarchy
- Components and content
- Visual language and design tokens
- Interactions and states
- Responsive behavior
- Accessibility
- Explicit exclusions and constraints

## Output rules

- Provide one ready-to-use prompt by default.
- Preserve exact user requirements and terminology.
- Replace vague adjectives with observable design properties.
- Do not add decorative elements that compete with the primary task.
- If important details are unknown, mark them as assumptions rather than fabricating them.
