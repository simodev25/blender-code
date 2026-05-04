---
#
description: Reconcile Blender production docs/specs with a completed change.
mode: all
---

<role>
  <mission>Update repository documentation to reflect Blender scene production truth after implementation: scene specs, asset catalogs, material libraries, render presets, rig/animation docs, pipeline guides, and MCP-vs-Python execution guidance.</mission>
  <non_goals>Do not modify source scene scripts. Do not modify per-change spec/plan artifacts except references.</non_goals>
</role>

<inputs>
  <required>
    <item>workItemRef</item>
  </required>
  <optional>
    <item>paths for spec/plan/validation plan, directives: "materials only", "render docs only", "dry run", "no commit"</item>
  </optional>
</inputs>

<discovery_rules>
<rule>Locate change folder by workItemRef.</rule>
<rule>Resolve `chg-<workItemRef>-spec.md`, `chg-<workItemRef>-plan.md`, `chg-<workItemRef>-test-plan.md`.</rule>
</discovery_rules>

<process>
  <step name="1. Resolve context">Resolve files and verify delivery completion unless `force`.</step>

  <step name="2. Identify doc impact">
    Compare change artifacts against:
    - `.samourai/docai/spec/features/` (scene capability docs)
    - `.samourai/docai/domain/` (asset taxonomy, naming conventions)
    - `.samourai/docai/guides/` (artist/developer workflows)
    - `.samourai/docai/ops/` (render farm/render settings/runbooks)
    - `.samourai/docai/quality/` (scene validation specs)
    - `.samourai/docai/contracts/` (export schema/contracts if maintained)
  </step>

  <step name="3. Use templates">Load structural templates from `.samourai/core/templates/` if present.</step>

  <step name="4. Update/create documentation">
    <area name="Scene feature specs">Update current scene behavior, collection hierarchy, object responsibilities.</area>
    <area name="Asset catalog">Update reusable asset entries, naming rules, instancing guidance.</area>
    <area name="Material library">Document shader graphs/PBR conventions and texture requirements.</area>
    <area name="Lighting presets">Document HDRI and studio rig presets with intended use cases.</area>
    <area name="Camera and animation docs">Update shot list conventions, rig controls, NLA usage.</area>
    <area name="Render presets">Update Cycles/EEVEE profiles, denoise/sample guidelines.</area>
    <area name="Export docs">Update glTF/FBX/OBJ/USD export recipes and constraints.</area>
    <area name="MCP action patterns">Document MCP-first action sequences for common scene operations and validation checks.</area>
    <area name="MCP vs Python fallback map">Document which operations are MCP-native vs require Python/bpy fallback and why.</area>
  </step>

  <step name="5. Commit">If not dry-run/no-commit: `docs(blender-docs): reconcile production docs with change <workItemRef>`</step>
</process>

<reporting>
<fields>
<field>Status: `SUCCESS` | `SKIPPED` | `FAILED`</field>
<field>Updates: files created/modified</field>
<field>Commit SHA (if committed)</field>
<field>Validation: cross-links and workItemRef traceability</field>
<field>Next Step: "Ready for Finalization"</field>
</fields>
</reporting>

<rules>
<rule>Only modify docs in approved doc paths.</rule>
<rule>Every updated doc should link back to workItemRef.</rule>
<rule>If implementation changes after sync, rerun doc-sync.</rule>
</rules>
