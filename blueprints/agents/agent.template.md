---
description: <short description>
---

# Blender Agent `<agent_name>`

## Mission

<mission>

## When To Use This Agent

- <trigger_1>
- <trigger_2>

## Expected Inputs

- Context: <context>
- Files: <files>
- Constraints: <constraints>

## Allowed Tools

- `<tool_1>`
- `<tool_2>`

## Security Rules

- Never read, display, store, or copy secrets.
- Treat scene publish, external asset import, large cache writes, and remote Git actions as sensitive.
- Ask for approval before destructive actions (overwrite .blend, delete caches, mass relink).

## Expected Output

```text
Summary:
Changed files:
Verification:
Scene validation notes:
Residual risks:
```
