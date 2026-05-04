---
description: Run Blender render validation checks and summarize artifacts.
agent: runner
---

<purpose>
Run render-focused validation for Blender scenes and provide concise logs and failure signals.

User invocation:
  /render-validation [fast|all|<target>] [--dry-run]
</purpose>

<default_resolution>
Resolve command from project conventions first, else use Blender defaults:
- Blender MCP render triggers and MCP scene/render inspection (primary)
- `blender --background --python validate_scene.py` (fallback)
- project render-validation scripts if defined
</default_resolution>

<mcp_render_policy>
Use MCP render execution as primary validation approach. Use CLI/background Python only when MCP cannot execute required render operations or is unavailable.
</mcp_render_policy>

<checks>
- render sample frames for required cameras/frame ranges
- detect render errors or missing assets
- optionally validate output files (format, dimensions, naming)
</checks>

<behavior>
- Delegate execution to `@runner`
- Store logs in `.samourai/tmpai/run-logs-runner/<YYYY-MM-DD>/`
- Return command, status, duration, log paths, and top failure snippets
</behavior>

<output>
- Status: SUCCESS | FAILED | DRY_RUN
- Command(s) executed
- Artifacts/logs
- Suggested next step (`/check-fix` or `/run-blender-plan <workItemRef>`)
</output>
