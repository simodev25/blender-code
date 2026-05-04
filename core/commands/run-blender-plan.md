---
#
description: Execute Blender implementation plan phases via MCP tools, with Python/bpy fallback.
agent: coder
subtask: true
---

<purpose>
Execute Blender production plan phases for a tracked change and keep plan evidence updated.
This is the general Blender plan executor: MCP-first by default, Python/bpy only when MCP cannot fulfill the action.

User invocation:
  /run-blender-plan <workItemRef> [directives]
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
1. Inspect: inspect scene/task state through Blender MCP before taking action.
2. Plan MCP: map each task to MCP operations first and define expected evidence.
3. Execute MCP: run task actions through MCP tools as the primary execution layer.
4. Verify MCP: confirm resulting scene/output state through MCP inspection and validation checks.
5. Python fallback: use Python/bpy only for uncovered operations; document fallback reason and scope.
</mcp_execution_policy>

<phase_execution_model>
Execute pending tasks in order and update plan after each completed task.

Typical Blender delivery phases include:
- Geometry creation/blockout and topology cleanup (MCP modeling/scene actions first, Python/bpy mesh scripts as fallback)
- Material/shader assignment and texture hookup (MCP material/slot actions first, Python/bpy node scripting as fallback)
- Lighting setup and look-dev iteration (MCP light/camera/world actions first, Python/bpy fallback for unsupported controls)
- Camera setup and shot framing/motion (MCP camera/transform/keyframe actions first, Python/bpy fallback for missing APIs)
- Animation blocking/polish and timeline cleanup (MCP timeline/keyframe actions first, Python/bpy fallback for advanced edits)
- Render optimization and output tuning (MCP render configuration/trigger first, Python/bpy fallback for uncovered settings)
- Export and packaging of final assets (MCP export actions first, Python/bpy fallback for unsupported exporters)

After each phase:
- validate required outputs
- add evidence in plan
- commit via `/commit` (one commit per phase unless directive says per task)
</phase_execution_model>

<quality_checks>
Use Blender-focused checks where applicable:
- Scene integrity (missing objects/data blocks)
- Material completeness
- Camera and animation keyframe integrity
- Render test frame sanity
- Export artifact validity
- MCP verification evidence captured for executed actions
- Python fallback audit (where fallback was used, why MCP was insufficient, and verification of parity)
</quality_checks>

<output>
Structured summary with:
- phases executed
- tasks completed
- validation evidence
- commit references
- next recommended command
</output>

<constraints>
- Do not skip unchecked plan tasks.
- Do not mark acceptance criteria PASSED without evidence.
- Keep edits minimal and traceable.
</constraints>
