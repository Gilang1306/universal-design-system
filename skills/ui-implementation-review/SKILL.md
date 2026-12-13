---
name: ui-implementation-review
description: Review frontend or mobile UI code against the Universal Design System, a design reference, responsive behavior, and accessibility requirements. Use before accepting generated UI code or opening a pull request.
---

# UI Implementation Review

Review implementation quality, not just visual resemblance.

## Inputs

- Source code or repository path
- Relevant screen design or approved reference
- `DESIGN.md` and canonical tokens
- Target platforms and viewport requirements

## Review sequence

1. Inspect project conventions before proposing code changes.
2. Trace the screen structure, components, styles, and data states.
3. Compare implementation with the approved design and semantic tokens.
4. Check responsive behavior at narrow, medium, and wide layouts.
5. Check loading, empty, error, disabled, focus, and success states where relevant.
6. Check keyboard navigation, labels, contrast, touch targets, and text scaling.
7. Identify duplicated patterns and opportunities to reuse existing components.
8. Report issues by severity with file paths and concrete evidence.
9. Suggest the smallest safe patch. Do not rewrite unrelated files.

## Severity

- Critical: blocks core task completion, exposes data, or creates a serious accessibility barrier.
- High: major workflow, layout, or interaction defect.
- Medium: inconsistent component behavior or responsive/accessibility gap.
- Low: cosmetic inconsistency with limited user impact.

## Output

Provide:
- Overall assessment
- Findings ordered by severity
- Exact file and component references
- Minimal recommended fixes
- Validation steps
- Remaining risks

Do not claim tests passed unless they were actually run. Do not commit, merge, or deploy without explicit user authorization.
