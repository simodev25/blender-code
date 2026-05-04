---
#
description: Analyze Blender production briefs for completeness and delivery readiness
agent: jira-analysis
subtask: true
---

<purpose>
Analyze a Blender production brief (ticket, scene request, or shot request) and report whether it is complete enough for specification.

User invocation: `/analyze-blender-brief <workItemRef>`
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` = first token matching `<PREFIX>-<number>` (e.g., `PDEV-123`, `GH-456`)
- `--depth <quick|deep>` optional (default: deep)
- If missing workItemRef:
  ```
  NEEDS_INPUT: workItemRef required
  Usage: /analyze-blender-brief <workItemRef>
  Example: /analyze-blender-brief GH-456
  ```
</parsing>
</inputs>

<process>
1. Read brief content from tracker/context.
2. Evaluate completeness across Blender production dimensions:
   - Required objects and scene composition
   - Materials/shaders/textures
   - Lighting setup (style, mood, rig)
   - Camera setup (focal length, framing, movements)
   - Animation requirements (timing, key actions, FPS)
   - Render settings (engine, samples, denoise, color management)
   - Output/export requirements (format, alpha, codecs, naming)
   - Technical constraints (polygon budget, memory/runtime budget)
   - MCP feasibility (which requirements can be fulfilled via MCP tools vs require Python/bpy)
3. Identify ambiguities, contradictions, missing production constraints.
4. Produce structured readiness report and next-step recommendation.
</process>

<output>
- Completeness score (/10)
- Missing requirements list by Blender domain
- Clarification questions for art/production owner
- Readiness verdict: READY / NEEDS REFINEMENT / BLOCKED
- MCP coverage estimate (percentage of requirements achievable via MCP tools)
- Recommended next command: `/write-blender-spec <workItemRef>`
</output>

<constraints>
- Never invent visual requirements.
- Keep questions concrete and production-actionable.
- Focus on brief quality, not implementation choices.
</constraints>
