---
description: Execute a Blender validation-first cycle for scene tasks before final production changes.
agent: tdd-orchestrator
subtask: true
---

<purpose>
Run a validation-first implementation cycle for Blender tasks: define failing validation checks first, then implement scene changes, then refine.

User invocation:
  /blender-validation-first <workItemRef> [phase|task]
</purpose>

<inputs>
  <item>workItemRef='$1' — required tracker reference.</item>
  <item>scope='$ARGUMENTS' — optional target phase/task description.</item>
</inputs>

<discovery_rules>
<rule>Locate change folder and load spec/plan/validation plan.</rule>
<rule>Use `chg-<workItemRef>-test-plan.md` as source of required validation checks.</rule>
</discovery_rules>

<mcp_execution_policy>
Validation checks and scene changes should use MCP tools as the primary mechanism:
- RED: define validation checks using MCP scene inspection where possible
- GREEN: apply scene changes via MCP tools first, Python/bpy only as fallback
- REFACTOR: optimize scene using MCP operations, fall back to Python for complex restructuring
</mcp_execution_policy>

<process>
1. Resolve target task(s) from plan.
2. For each task, invoke `@tdd-orchestrator` in Blender validation-first mode:
   - RED: write/execute failing validation checks (scene integrity, render checks, export checks)
   - GREEN: apply minimal scene changes to satisfy checks
   - REFACTOR: improve scene organization/performance while preserving outputs
3. Update plan task evidence.
4. Commit via `/commit` (one commit per completed task unless configured otherwise).
</process>

<output>
- tasks processed (COMPLETE/PARTIAL/BLOCKED)
- validations added/executed
- evidence and commit references
- next recommended command
</output>

<errors>
- missing plan/spec/validation plan → STOP with clear message
- unresolved GREEN after retries → BLOCKED and documented
</errors>
