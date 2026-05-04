---
#
description: Execute Blender MCP-first implementation plan phases for a change.
agent: coder
subtask: true
---

<purpose>
Execute Blender production plan phases using MCP tools as the primary execution method, with Python/bpy fallback only when explicitly required by the plan.

User invocation:
  /execute-blender-mcp-plan <workItemRef> [directives]
</purpose>

<inputs>
  <item>workItemRef='$1' — required tracker reference.</item>
  <item>directives='$ARGUMENTS' — optional execution directives.</item>
</inputs>

<discovery_rules>
<rule>Locate change folder: `.samourai/docai/changes/**/*--<workItemRef>--*/`</rule>
<rule>Plan file: `chg-<workItemRef>-plan.md`</rule>
<rule>Spec file: `chg-<workItemRef>-spec.md`</rule>
<rule>Validation plan file: `chg-<workItemRef>-test-plan.md`</rule>
</discovery_rules>

<mcp_execution_policy>
For each plan task:
1. **Check execution method** tag: `[MCP]`, `[Python]`, or `[Hybrid]`
2. **MCP tasks**: Execute via Blender MCP tools directly
3. **Python tasks**: Write and execute bpy script via MCP code execution or CLI
4. **Hybrid tasks**: Execute MCP portion first, then Python portion
5. **Verify every task** via MCP scene inspection after execution
6. **Report MCP action results** inline in plan evidence
</mcp_execution_policy>

<phase_execution_model>
Execute pending tasks in order and update plan after each completed task.

MCP-first Blender delivery phases:
- Scene inspection via MCP (baseline state capture)
- Object creation/modification via MCP tools
- Material/shader assignment via MCP (Python fallback for complex node wiring)
- Lighting setup via MCP tools
- Camera setup and framing via MCP
- Animation keyframing via MCP (Python fallback for complex drivers)
- Render execution via MCP
- Export via MCP tools
- Verification via MCP scene inspection

After each phase:
- Verify via MCP inspection
- Record MCP actions taken as evidence
- Commit via `/commit` (one commit per phase unless directive says per task)
</phase_execution_model>

<quality_checks>
Use MCP-first checks:
- Scene integrity via MCP inspection (missing objects/data blocks)
- Material completeness via MCP (all slots assigned)
- Camera and animation state via MCP
- Render test frame via MCP
- Export artifact validity via MCP or filesystem check
- Python fallback audit: was Python used where MCP would suffice?
</quality_checks>

<output>
Structured summary with:
- phases executed (MCP vs Python breakdown)
- MCP actions taken per phase
- Python fallback instances with justification
- validation evidence from MCP inspection
- commit references
- next recommended command
</output>

<constraints>
- Do not use Python/bpy for tasks marked `[MCP]` in the plan.
- Do not skip MCP verification after each phase.
- Do not mark acceptance criteria PASSED without MCP inspection evidence.
- Keep edits minimal and traceable.
</constraints>
