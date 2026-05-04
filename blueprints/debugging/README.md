# Blender Scene Debugging Blueprint

## Role

This blueprint frames a reproducible Blender investigation: symptom, hypotheses, observations, root cause, and fix proposal for scene or pipeline failures.

## When To Use

- To diagnose render errors, script failures, or modifier stack issues.
- To document broken textures, missing assets, or scene regressions.
- Before changing a scene or script when the cause is not proven.

## Expected Files

- `debug.blueprint.yaml`: diagnostic contract.
- `debug-report.template.md`: fillable report.

## Minimal Example

```text
Produce a debug report for black frames in the volumetric lighting shot.
```
