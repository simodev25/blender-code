# Blender Agents Blueprint

## Role

This blueprint standardizes Blender-Code agent creation: mission, scene triggers, permissions, allowed tools, Blender-specific inputs, outputs, and limits.

## When To Use

- To add a Blender agent under `.opencode/agent/`.
- To adapt a scene-focused agent for OpenCode or VS Code.
- To define what scene actions are sensitive (publish, overwrite, relink, heavy render jobs).

## Expected Files

- `agent.blueprint.yaml`: agent generation contract.
- `agent.template.md`: Blender agent skeleton.

## Minimal Example

```text
Create a scene-reviewer agent with read, search, edit, and shell_readonly tools.
It must never publish, merge, or overwrite production scenes without human approval.
```
