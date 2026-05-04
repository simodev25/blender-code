---
#
description: Generate MCP-first Blender action specification for a change.
agent: spec-writer
subtask: true
---

<purpose>
Generate a Blender change specification that explicitly classifies each required action as MCP-native or Python-fallback.

User invocation: /write-blender-action-spec <workItemRef>

Writes/updates: `chg-<workItemRef>-spec.md` in the canonical change folder.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` = first token matching `<PREFIX>-<number>`
- If missing:
  ```
  NEEDS_INPUT: workItemRef required
  Usage: /write-blender-action-spec <workItemRef>
  Example: /write-blender-action-spec GH-456
  ```
</parsing>
</inputs>

<mcp_first_principle>
Every action in the spec must be classified:
- **MCP-native**: can be fully executed via Blender MCP tools (create object, set material, adjust light, move camera, render frame, export file)
- **Python-fallback**: requires bpy scripting (complex procedural generation, custom operators, geometry nodes wiring, batch processing, advanced constraint setup)
- **Hybrid**: MCP for setup, Python for specific logic (e.g., MCP creates objects, Python wires geometry nodes)

The spec must maximize MCP-native actions and justify every Python fallback.
</mcp_first_principle>

<process>
1. Resolve change folder per repo conventions.
2. Run `/inspect-blender-scene` to understand current scene state.
3. Gather planning context and brief requirements.
4. Delegate to `@spec-writer` to produce MCP-first spec sections:
   - Scene actions catalog (each classified as MCP/Python/Hybrid)
   - MCP action sequence (ordered MCP tool calls)
   - Python fallback justification (why MCP cannot handle each case)
   - Acceptance criteria with MCP verification methods
   - Definition of done with MCP-verifiable outcomes
5. Report spec path and recommended next step.
</process>

<output>
- Created/updated spec path
- MCP coverage ratio (percentage of actions that are MCP-native)
- Python fallback list with justifications
- Recommendation: `/write-blender-mcp-plan <workItemRef>`
</output>

<constraints>
- Classify every action. No unclassified actions.
- Python fallback requires explicit justification.
- Keep acceptance criteria MCP-verifiable where possible.
</constraints>
