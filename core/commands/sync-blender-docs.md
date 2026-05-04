---
#
description: Sync Blender production documentation after scene change implementation.
agent: doc-syncer
subtask: true
---

<purpose>
Update project documentation so it reflects the current Blender production truth after a change.

User invocation:
  /sync-blender-docs <workItemRef> [directives]
</purpose>

<scope>
Focus documentation sync on:
- Asset catalogs
- Material libraries and shader references
- Scene documentation (layout, object groups, camera setup)
- Render preset documentation
- Export/delivery conventions
- MCP action patterns and Python fallback documentation
</scope>

<process>
1. Resolve change artifacts for workItemRef.
2. Verify implemented scene outputs and accepted decisions.
3. Delegate to `@doc-syncer` to update Blender documentation targets.
4. Summarize created/updated files and any remaining doc gaps.
</process>

<output>
- Status: success | dry-run | aborted
- Files updated/created
- Blender doc domains synced
- Recommended next step (`/review-blender-scene` or `/blender-verdict`)
</output>

<constraints>
- Do not modify source scene files in this command.
- Keep docs present-tense and delivery-accurate.
</constraints>
