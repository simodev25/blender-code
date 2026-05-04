---
#
description: Generate or update Blender scene validation plan
agent: test-plan-writer
subtask: true
---

<purpose>
Create or update a complete Blender validation plan for a tracked change.

User invocation: `/write-blender-validation-plan <workItemRef> [options]`

Writes/updates: `chg-<workItemRef>-test-plan.md`.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` = first token matching `<PREFIX>-<number>`
- remaining args = optional focus flags
- If missing:
  ```
  NEEDS_INPUT: workItemRef required
  Usage: /write-blender-validation-plan <workItemRef>
  Example: /write-blender-validation-plan GH-456
  ```
</parsing>
</inputs>

<process>
1. Resolve change folder, spec, and plan when available.
2. Delegate to `@test-plan-writer` for Blender-specific validation strategy:
   - Scene integrity checks (collections, transforms, missing links)
   - Material completeness validation (all required slots assigned)
   - Render output verification (sample frames, noise/artifact thresholds)
   - Animation smoothness checks (timing, interpolation, continuity)
   - Export format compliance (format schema, naming, importability)
   - Polygon budget adherence and performance checks
   - MCP inspection-based validation (use MCP tools to verify scene state where possible)
3. Ensure each acceptance criterion has validation coverage.
4. Report created path and execution next step.
</process>

<output>
- Created/updated validation plan path
- Coverage summary (criteria covered / gaps)
- Recommendation: `/run-blender-plan <workItemRef>` or `/execute-blender-mcp-plan <workItemRef>`
</output>

<constraints>
- Derive validation from spec/plan only.
- Mark uncovered items as TODO with explicit open questions.
- Only write the test-plan file.
</constraints>
