---
#
description: Generate MCP-first implementation plan for a Blender change.
agent: plan-writer
subtask: true
---

<purpose>
Generate a phased implementation plan that prioritizes MCP tool execution over Python scripting.

User invocation: /write-blender-mcp-plan <workItemRef>

Writes/updates: `chg-<workItemRef>-plan.md` in the canonical change folder.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` = first token matching `<PREFIX>-<number>`
- If missing:
  ```
  NEEDS_INPUT: workItemRef required
  Usage: /write-blender-mcp-plan <workItemRef>
  Example: /write-blender-mcp-plan GH-456
  ```
</parsing>
</inputs>

<mcp_first_planning>
Plan phases must follow this execution priority:

1. **MCP Inspection Phase**: Query current scene state via MCP
2. **MCP Action Phases**: Execute scene changes via MCP tools (create, modify, delete, configure)
3. **Python Fallback Phases**: Only for operations that MCP cannot handle (clearly marked)
4. **MCP Verification Phase**: Validate all changes via MCP inspection
5. **MCP Render/Export Phase**: Render and export via MCP tools

Each task in the plan must specify:
- Execution method: `[MCP]`, `[Python]`, or `[Hybrid]`
- MCP tool(s) to use (when applicable)
- Verification method (prefer MCP inspection)
</mcp_first_planning>

<process>
1. Resolve change folder, spec, and current scene state.
2. Delegate to `@plan-writer` with MCP-first planning context.
3. Ensure every phase starts with MCP inspection.
4. Ensure verification is MCP-based.
5. Group Python fallback tasks into dedicated phases.
6. Report plan path and coverage.
</process>

<output>
- Created/updated plan path
- Phase count (MCP vs Python)
- MCP coverage ratio
- Recommendation: `/execute-blender-mcp-plan <workItemRef>` or `/run-blender-plan <workItemRef>`
</output>

<constraints>
- Every task labeled with execution method.
- Python phases require justification comment.
- Verification steps must use MCP inspection.
</constraints>
