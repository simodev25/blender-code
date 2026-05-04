---
#
description: Run Blender quality validation and summarize output artifacts.
agent: runner
---

<purpose>
Run Blender-oriented quality checks and provide concise result summaries with log pointers.

User invocation:
  /check-blender-output [fast|all|render|export] [--dry-run]
</purpose>

<default_checks>
Prefer these checks when available:
1. `blender --background --python validate_scene.py`
2. Render representative test frames (or short range)
3. Verify export integrity for required deliverables
</default_checks>

<resolution>
Resolve commands from project conventions first (`.samourai/AGENTS.md`, repo scripts), then Blender defaults.
Always execute from repository root via `@runner`.
</resolution>

<behavior>
- Save logs under `.samourai/tmpai/run-logs-runner/<YYYY-MM-DD>/`
- Return command, exit code, duration, artifacts, and top failure snippet.
- Do not modify files or auto-fix failures.
</behavior>

<output>
- Status: SUCCESS | FAILED | DRY_RUN
- Executed command(s)
- Artifact/log paths
- Next step: `/check-fix` or `/run-blender-plan <workItemRef>` if failures are scene-related
</output>
