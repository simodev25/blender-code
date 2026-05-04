---
#
description: Execute Blender implementation plan phases for a change.
agent: coder
subtask: true
---

<purpose>
Execute Blender production plan phases for a tracked change and keep plan evidence updated.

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

<phase_execution_model>
Execute pending tasks in order and update plan after each completed task.

Typical Blender delivery phases include:
- Geometry creation/blockout and topology cleanup
- Material/shader assignment and texture hookup
- Lighting setup and look-dev iteration
- Camera setup and shot framing/motion
- Animation blocking/polish and timeline cleanup
- Render optimization and output tuning
- Export and packaging of final assets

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
