---
#
description: Interactive planning session for a Blender scene change before writing spec.
agent: plan-writer
subtask: true
---

<purpose>
Guide an interactive planning session for a Blender production change.

User invocation:
  /plan-blender-change [<workItemRef>] [brief/context]

This command is planning-only (no file writes). It prepares complete context for `/write-blender-spec`.
</purpose>

<inputs>
  <item>rawArguments: content after command name (`$ARGUMENTS`).</item>
  <item>workItemRefHint: first token matching `<PREFIX>-<digits>` (optional).</item>
  <item>briefSeed: remaining free text (optional).</item>
</inputs>

<session_flow>
1. Resolve/confirm workItemRef.
2. Restate the scene goal in plain language and confirm.
3. Elicit Blender planning details:
   - Scene objects (required assets, hierarchy, constraints)
   - Materials/shaders/textures (style, references, realism level)
   - Lighting setup (key/fill/rim/HDRI, time-of-day, mood)
   - Camera work (shots, focal lengths, movement paths)
   - Animation sequences (timeline, key actions, FPS, loops)
   - Render engine/settings (Cycles/Eevee, samples, denoise)
   - Target output (resolution, frame range, file format, codec)
   - Export requirements (FBX/GLB/USD/Alembic and naming)
   - Performance constraints (polygon budget, memory/render-time budget)
   - MCP feasibility (which actions are MCP-native vs require Python/bpy fallback)
4. Define acceptance criteria in observable visual/output terms (prefer MCP-verifiable outcomes).
5. Capture blockers and open questions.
6. Emit `<blender_change_planning_summary>` and recommend `/write-blender-spec <workItemRef>`.
</session_flow>

<constraints>
- Do not write files or modify git state.
- Do not propose implementation task lists (that belongs to plan generation).
- Never invent missing brief details; surface them as questions.
</constraints>
