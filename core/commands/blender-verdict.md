---
#
description: Evaluate Blender scene readiness and produce GO/NO-GO verdict
agent: verdict
subtask: true
---

<purpose>
Evaluate whether a Blender scene change is ready for handoff/review/release.

User invocation: `/blender-verdict <workItemRef>`
</purpose>

<hard_gates>
All must pass for GO:
- Scene renders without errors
- All required scene objects are present
- Required materials are assigned
- MCP scene inspection confirms required state (when MCP is available)
</hard_gates>

<soft_gates>
Used for quality warning profile:
- Render quality (noise/artifacts/composition)
- Animation smoothness and continuity
- Export formats tested and importable
- MCP coverage ratio acceptable (minimal Python fallback)
</soft_gates>

<process>
1. Locate change artifacts and scene validation evidence.
2. Delegate to `@verdict` with Blender gate criteria.
3. Produce GO/NO-GO verdict with evidence per gate.
</process>

<output>
- Gate table with evidence
- Risk level
- Verdict: GO | NO-GO
- Required remediation actions (if NO-GO)
</output>

<constraints>
- Never issue GO when any hard gate fails.
- Verdict is advisory for human final approval.
</constraints>
