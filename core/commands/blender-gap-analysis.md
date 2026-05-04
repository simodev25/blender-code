---
#
description: Analyze gaps between Blender brief, spec, plan, validation, and scene content
agent: gap-analysis
subtask: true
---

<purpose>
Compare Blender change artifacts and actual scene deliverables to identify missing coverage, mismatches, and unresolved requirements.

User invocation: `/blender-gap-analysis <workItemRef>`
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `workItemRef` required (`<PREFIX>-<number>`)
- optional `--scope <brief-vs-spec|spec-vs-plan|plan-vs-scene|all>`
</parsing>
</inputs>

<process>
1. Locate change folder and read brief/spec/plan/validation plan.
2. Gather scene evidence from `.blend` outputs and delivery notes when present.
3. Delegate to `@gap-analysis` for Blender-specific traceability checks:
   - Brief → Spec: all production requirements captured?
   - Spec → Plan: each requirement has executable tasks?
   - Plan → Scene: required objects/materials/lighting/cameras/animation delivered?
   - Spec → Validation: each acceptance criterion verifiable?
   - MCP coverage: operations using Python/bpy where MCP tools would suffice?
4. Generate severity-ranked gap report with remediation suggestions.
</process>

<output>
- Coverage matrix by Blender domain
- Gap list (critical/major/minor)
- MCP coverage gaps (Python fallback used where MCP would suffice)
- PASS/FAIL verdict
- Recommended next command (`/run-blender-plan` or `/review-blender-scene`)
</output>

<constraints>
- Distinguish intentional non-goals from true gaps.
- Cite explicit evidence for each reported gap.
</constraints>
