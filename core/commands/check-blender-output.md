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
1. MCP inspection-based scene/material/camera/animation/export validation (primary)
2. MCP-triggered representative test renders (or short range)
3. `blender --background --python validate_scene.py` as fallback when MCP coverage is insufficient
</default_checks>

<mcp_verification_policy>
MCP verification is the primary approach. CLI/background Python validation is fallback-only and should be explicitly identified as such in summaries.
</mcp_verification_policy>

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
