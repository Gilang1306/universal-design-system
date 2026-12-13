# Universal Design System

A framework-agnostic foundation for building consistent, accessible, responsive digital products across web, mobile, and desktop.

## Principles

- **Universal:** usable across products, teams, and technology stacks.
- **Token-first:** design decisions are defined once and exported to platform adapters.
- **Composable:** foundations, components, patterns, and templates stay modular.
- **Accessible:** accessibility is a baseline, not a finishing step.
- **Portable:** framework-specific implementations consume the same design language.
- **Human-approved:** generated designs and code are reviewed before adoption.

## Repository map

| Path | Purpose |
| --- | --- |
| `tokens/` | Canonical design-token source |
| `themes/` | Semantic light and dark theme values |
| `guidelines/` | Design and accessibility principles |
| `components/` | Framework-independent component specifications |
| `adapters/` | Platform exports such as CSS, Tailwind, React Native, and Android |
| `skills/` | Reusable instructions for AI design and development agents |
| `templates/` | Starting points for common product types |
| `scripts/` | Validation and export utilities |

## Source of truth

JSON files in `tokens/` and `themes/` are the canonical values. Platform adapters are derived outputs and must not silently redefine token values. `DESIGN.md` explains how humans and AI agents should apply the system.

## Getting started

1. Read [DESIGN.md](./DESIGN.md).
2. Review the foundations in [tokens](./tokens/).
3. Select a theme from [themes](./themes/).
4. Follow the guidance in [guidelines](./guidelines/).
5. Implement platform-specific adapters without changing the canonical token source.

## Status

This repository is in its foundation stage. Token values are initial defaults, not a final brand identity. Components, adapters, skills, automated validation, and Stitch MCP integration will be added in subsequent iterations.

## License

MIT. See [LICENSE](./LICENSE).
