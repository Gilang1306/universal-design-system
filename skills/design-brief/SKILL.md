---
name: design-brief
description: Turn a product idea or feature request into a structured, implementation-ready UI design brief. Use before generating screens, especially when goals, users, flows, responsive needs, or constraints are unclear.
---

# Design Brief

Create a concise, testable design brief before any UI generation.

## Required process

1. Identify the product type, target platform, primary user, and main task.
2. Extract the user goal and the business or product outcome.
3. Define the screen list and the primary journey between screens.
4. Identify content, data, actions, empty states, loading states, and error states.
5. Record responsive requirements, accessibility needs, and technical constraints.
6. Read the repository's `DESIGN.md` and relevant token files. Treat them as the visual source of truth.
7. Separate confirmed facts from assumptions. Ask only for missing information that materially blocks design.

## Output format

Produce these sections:

- Product context
- Target users and primary jobs
- Design goals
- Screen inventory
- Key user flows
- Content and data requirements
- Interaction and state requirements
- Responsive behavior
- Accessibility requirements
- Technical constraints
- Open questions and assumptions
- Acceptance criteria

## Rules

- Do not invent product capabilities, data, or business rules.
- Prefer realistic content over lorem ipsum.
- Keep the brief focused on user tasks, not visual decoration.
- Do not generate implementation code unless explicitly requested.
- Do not start a costly or irreversible action without user approval.
