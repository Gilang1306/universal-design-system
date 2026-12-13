---
name: design-system-sync
description: Inspect a product's UI or Stitch project and reconcile its visual language with this repository's canonical design tokens and DESIGN.md. Use when extracting, applying, or updating a design system.
---

# Design System Sync

Keep the shared design system and product-specific brand themes separate.

## Process

1. Read the canonical token files and `DESIGN.md`.
2. Inspect the supplied source UI or Stitch project.
3. Identify colors, typography, spacing, radius, elevation, and recurring component patterns.
4. Map observed values to existing semantic tokens wherever possible.
5. Propose new tokens only when a recurring need cannot be represented by existing tokens.
6. Put product identity overrides under `themes/brand/<product>/`; do not change shared primitives to satisfy one brand.
7. Identify inconsistencies, missing states, and accessibility risks.
8. Present a change proposal before modifying canonical tokens.
9. After approval, update documentation and all affected adapters together.

## Mapping rules

- Prefer semantic roles such as text, surface, border, action, and status.
- Do not create a token for a one-off pixel adjustment.
- Do not silently rename or repurpose existing tokens.
- Preserve source values and explain any normalization.
- Mark inferred values as estimates.

## Deliverables

- Token mapping table
- Brand-specific overrides, if needed
- Proposed additions or deprecations
- Component patterns discovered
- Accessibility and contrast issues
- Adapter files requiring regeneration
