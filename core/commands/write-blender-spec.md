---
#
description: Generate canonical Blender scene specification
agent: spec-writer
subtask: true
---

<purpose>
Generate a complete Blender scene specification from validated planning context.

User invocation: `/write-blender-spec <workItemRef>`

Writes/updates: `chg-<workItemRef>-spec.md` in the canonical change folder.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` = first token matching `<PREFIX>-<number>`
- If missing:
  ```
  NEEDS_INPUT: workItemRef required
  Usage: /write-blender-spec <workItemRef>
  Example: /write-blender-spec PDEV-123
  ```
</parsing>
</inputs>

<process>
1. Resolve change folder per repo conventions.
2. Gather approved Blender planning context.
3. Delegate to `@spec-writer` to produce Blender-focused spec sections:
   - Scene objects catalog (required objects, grouping, scale)
   - Material requirements (PBR/shader constraints, texture sets)
   - Lighting setup (rig, mood, intensity intent)
   - Camera positions/movements (shot list, framing constraints)
   - Animation timeline (FPS, ranges, key beats)
   - Render settings (engine, quality, color management)
   - Export specifications (formats, naming, delivery artifacts)
   - Acceptance criteria and definition of done in production terms
   - MCP action classification (each requirement tagged as MCP-native, Python-fallback, or Hybrid)
4. Report spec path and recommended next step.
</process>

<output>
- Created/updated spec path
- MCP coverage ratio (percentage of requirements that are MCP-native)
- Recommendation: `Run /write-plan <workItemRef>`, then `/write-blender-validation-plan <workItemRef>`, then `/run-blender-plan <workItemRef>`
</output>

<constraints>
- Do not invent scene requirements.
- Only write the canonical spec file.
- Keep specification implementation-agnostic but production-concrete.
</constraints>
