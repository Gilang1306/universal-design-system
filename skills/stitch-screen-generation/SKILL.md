---
name: stitch-screen-generation
description: Plan and generate UI screens with Google Stitch MCP while enforcing this repository's design tokens, UX rules, and approval gates. Use for new screens, redesigns, or design variants.
---

# Stitch Screen Generation

Use Stitch as the screen-generation engine and this repository as the design-system authority.

## Preconditions

- Stitch MCP is connected and its available tools have been inspected.
- The user has approved the design brief or supplied enough detail to proceed.
- `DESIGN.md`, the relevant theme, and token files have been read.
- API keys remain in the MCP client's secret configuration; never place secrets in prompts or repository files.

## Workflow

1. Confirm the Stitch project and target screen context.
2. Prepare a prompt using the `prompt-refinement` workflow.
3. Include semantic token intent and component behavior, not only raw color values.
4. Generate the initial screen.
5. Inspect the result against the brief and design-system rules.
6. Iterate only on identified gaps: hierarchy, spacing, typography, component consistency, responsive layout, or states.
7. Present the result and unresolved issues for human review.
8. Do not treat generated output as approved production UI until the user approves it.

## Review criteria

- Does the screen support the primary user task?
- Is the information hierarchy clear?
- Are semantic colors and typography consistent with the selected theme?
- Are interactive states and feedback represented?
- Does the layout adapt to the requested viewport?
- Are accessibility requirements considered?
- Is realistic content used?

## Safety

- Never expose API keys, OAuth tokens, or private project data.
- Do not overwrite an existing approved screen without explicit user intent.
- Do not claim that Stitch actions succeeded unless the MCP tool confirms success.
