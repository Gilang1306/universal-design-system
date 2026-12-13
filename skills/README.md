# Agent Skills

This repository contains independently authored, reusable workflows following the Agent Skills convention. Each skill has a `SKILL.md` entry point and may later include `references/`, `scripts/`, and `examples/`.

## Initial skills

| Skill | Purpose |
| --- | --- |
| [design-brief](./design-brief/SKILL.md) | Convert product intent into a structured design brief |
| [prompt-refinement](./prompt-refinement/SKILL.md) | Prepare precise prompts for UI generation |
| [stitch-screen-generation](./stitch-screen-generation/SKILL.md) | Generate and review screens through Stitch MCP |
| [design-system-sync](./design-system-sync/SKILL.md) | Map UI patterns to canonical tokens and brand themes |
| [ui-implementation-review](./ui-implementation-review/SKILL.md) | Review code against design, responsive, and accessibility rules |

## Conventions

- Keep each skill focused on one repeatable task.
- Read `../../DESIGN.md` and relevant token files before UI work.
- Prefer semantic tokens over hard-coded values.
- Keep secrets outside the repository.
- Require human approval before destructive or production-impacting changes.
- Add scripts only when they provide deterministic validation or automation.

## Upstream references

The workflows are independently authored. Google Labs Code's [Stitch Skills](https://github.com/google-labs-code/stitch-skills) is listed as an ecosystem reference in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
