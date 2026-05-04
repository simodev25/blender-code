# Blender Project Bootstrap Blueprint

## Role

This blueprint initializes a Blender project with Blender-Code instructions: scene context, agent conventions, documentation references, and scene safety guardrails.

## When To Use

- When onboarding an existing Blender repository.
- After installing Blender-Code into a target project.
- When `.samourai/AGENTS.md` must be created or realigned for Blender production.

## Expected Files

- `project-bootstrap.blueprint.yaml`: generation contract.
- `AGENTS.template.md`: project instructions template.

## Minimal Example

```text
Generate .samourai/AGENTS.md for a Blender environment project using
blueprints/project-bootstrap/project-bootstrap.blueprint.yaml.
```
