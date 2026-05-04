---
#
description: Review Blender scene deliverables against spec and plan; append remediation phase if needed.
agent: reviewer
subtask: true
---

<purpose>
Review a Blender scene change against spec, plan, and production quality expectations.

User invocation:
  /review-blender-scene <workItemRef> [directives]
</purpose>

<inputs>
  <item>workItemRef='$1' — required tracker reference.</item>
  <item>directives='$ARGUMENTS' — optional scope directives.</item>
</inputs>

<discovery_rules>
<rule>Locate change folder from workItemRef.</rule>
<rule>Load `chg-<workItemRef>-spec.md` and `chg-<workItemRef>-plan.md`.</rule>
<rule>Use produced scene evidence (.blend notes, renders, exports) when available.</rule>
<rule>Include MCP scene inspection evidence for current scene state verification.</rule>
</discovery_rules>

<mcp_inspection>
Use Blender MCP scene inspection as part of review to validate object/material/light/camera/animation/render state against spec and plan evidence.
</mcp_inspection>

<review_focus>
Evaluate and report issues in these Blender-specific categories:
- Missing or incorrect scene objects
- Wrong or incomplete material assignments
- Lighting issues (intent mismatch, artifacts, exposure issues)
- Camera setup issues (framing, focal length, movement)
- Animation gaps (timing, continuity, missing keys)
- Render setting mismatches vs specification
- Export/delivery mismatch (format, naming, integrity)
- MCP action efficiency — Python used where equivalent MCP tool/action exists
</review_focus>

<remediation_phase>
If findings exist, append a remediation phase to `chg-<workItemRef>-plan.md` with actionable checkbox tasks and acceptance criteria.
</remediation_phase>

<output>
- Review summary (PASS/FAIL)
- Findings list with severity and evidence
- Plan update result (phase added or none)
- Recommended next command (`/run-blender-plan <workItemRef>`)
</output>

<constraints>
- Only modify plan file for remediation task insertion.
- Do not edit source scene/spec directly in this command.
</constraints>
