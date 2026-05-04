# Blender-Code Blueprints

A blueprint is a reusable production model for Blender-Code artifacts: scene workflows, Blender-focused agents and skills, production briefs, scene review checklists, validation plans, debugging reports, and safety policies.

## Why Blueprints Exist

Blueprints make Blender scene delivery repeatable and reviewable. They help teams:

- standardize scene deliverables across artists, TDs, and AI agents;
- make required inputs explicit before any scene change;
- reduce avoidable production risk (broken links, oversized files, unsafe scripts);
- keep templates short, auditable, and versioned.

## How Agents Should Use Them

An agent should read the target blueprint `README.md`, then use:

1. the `*.blueprint.yaml` file as the generation contract,
2. the Markdown template as the content baseline.

Example:

```text
Use blueprints/agents/agent.blueprint.yaml to create a scene-reviewer agent.
Render the result to .opencode/agent/scene-reviewer.md after human approval.
```

## Available Blueprints

| Blueprint | Purpose |
| --- | --- |
| `project-bootstrap/` | Initialize Blender project operating instructions and conventions. |
| `agents/` | Generate Blender-specialized agents. |
| `skills/` | Generate reusable Blender production skills. |
| `workflows/` | Define end-to-end Blender scene workflows. |
| `scene-review/` | Structure Blender scene review criteria and findings. |
| `jira/` | Draft Blender production briefs (legacy folder name, brief-focused content). |
| `github/` | Prepare Blender change PR descriptions and reviews. |
| `debugging/` | Produce Blender scene debugging reports. |
| `testing/` | Produce Blender scene validation plans. |
| `scene-safety/` | Define scene safety policy and governance checks. |

## Naming Conventions

- Directories use kebab-case.
- YAML contracts use `<name>.blueprint.yaml`.
- Templates use `<name>.template.md` or checklist names such as `scene-review-checklist.md`.
- Variables use `<placeholder>` syntax.
- Generated artifacts should reference the source blueprint when useful for maintenance.

## Scene Safety Rules

- Never embed secrets or credentials in scripts, links, or comments.
- Treat overwrite of `.blend` scenes, cache purge, asset relinking, publish, and branch merge as sensitive actions.
- Validate external asset licensing before inclusion.
- Track large render/cache outputs intentionally and avoid accidental repository bloat.
- Keep temporary artifacts under `.samourai/tmpai/` and local state under `.samourai/ai/local/`.
