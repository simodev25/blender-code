---
#
description: Inspect Blender scene state via MCP tools and produce structured scene report.
agent: runner
---

<purpose>
Inspect the current Blender scene using MCP tools and produce a structured scene state report.

This is the foundational MCP inspection command — used before planning, implementing, or reviewing scene changes.

User invocation:
  /inspect-blender-scene [--scope objects|materials|lights|cameras|animations|modifiers|all] [--detail summary|full]
</purpose>

<mcp_execution_policy>
This command uses Blender MCP exclusively. No Python/bpy fallback.

1. Connect to Blender via MCP
2. Query scene state using MCP inspection tools
3. Structure results as a scene report
4. No scene modifications permitted
</mcp_execution_policy>

<inspection_domains>
- **Objects**: hierarchy, collections, transforms, visibility, instancing
- **Materials**: assignments, shader node trees, texture references, color spaces
- **Lights**: types, energy, color, shadow settings, HDRI environment
- **Cameras**: focal length, clipping, DOF, active camera, render resolution
- **Animations**: keyframes, drivers, constraints, NLA strips, frame range
- **Modifiers**: modifier stacks, geometry nodes, particle systems
- **Render**: engine, samples, denoise, color management, output settings
- **Performance**: polycount, memory estimate, modifier complexity
</inspection_domains>

<output>
Structured scene report:
- Scene name and file path
- Object count and hierarchy summary
- Material assignments coverage
- Lighting setup summary
- Camera configuration
- Animation state
- Render settings
- Performance metrics
- Issues detected (missing textures, broken links, orphan data)
</output>

<constraints>
- Read-only: no scene modifications.
- MCP-only: do not fall back to Python for inspection.
- If MCP connection fails, report error with troubleshooting steps.
</constraints>
