# Blender Skills Blueprint

## Role

This blueprint describes how to create a reusable Blender production skill focused on one precise practice (scene assembly, lookdev checks, render optimization, asset validation, etc.).

## When To Use

- To capture Blender pipeline expertise.
- To guide an agent through a repeatable scene-production method.
- To create a skill under `.opencode/skills/project/`.

Skills are not slash commands. Do not generate `.opencode/command/**` files from
this blueprint, and do not document a skill as invokable with `/<skill-name>`.

## Expected Files

- `skill.blueprint.yaml`: generation contract.
- `skill.template.md`: `SKILL.md` structure.

## Minimal Example

```text
Create a "render-optimization" skill for Cycles/Eevee scene tuning and validation.
```
