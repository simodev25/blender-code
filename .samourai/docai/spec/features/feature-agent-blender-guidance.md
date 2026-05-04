---
id: SPEC-agent-blender-guidance
status: Current
created: 2026-05-04
last_updated: 2026-05-04
owners: [engineering]
service: agent-framework
labels: [blender, agent-guidance, knowledge-base]
version: 1.0
links:
  related_changes: ["GH-1"]
  knowledge_refs:
    - ../../knowledge/blender/camera-render-reference.md
  agent_instructions:
    - ../../../.opencode/agent/coder.md
    - ../../../.opencode/agent/designer.md
  checklist:
    - ../../../blueprints/scene-review/scene-review-checklist.md
summary: >
  Agent framework provides deterministic Blender camera and render configuration
  guidance through a canonical knowledge base, agent instruction integration, and
  measurable scene review criteria.
---

# Feature Specification: Agent Blender Guidance System

## Overview

The agent framework includes Blender-specific domain knowledge for camera positioning and render quality configuration. This guidance system ensures AI agents make correct, consistent decisions when working with Blender scenes via MCP tools.

## Current Capabilities

### Camera Configuration Defaults

Agents have access to deterministic camera setup guidance for Blender 4.x:

- **Focal length presets** per scene type (product visualization, architectural exterior, portrait close-up/environmental, environment/landscape, macro/close-up)
- **Camera positioning heuristic**: `camera_distance = subject_bounding_box_diagonal × focal_factor`
- **Sensor defaults**: 36mm × 24mm (full-frame equivalent)
- **Clipping plane profiles**: Standard scene, product/macro, architectural exterior

### Render Quality Defaults

Agents apply quality-tier-based render configuration:

- **Render engine selection rules**: Cycles (physically accurate) vs EEVEE (real-time/stylized)
- **Sample count tiers**: Preview (64+), Draft (128+), Production (256-512+)
- **Denoiser configuration**: OpenImageDenoise (OIDN) required for draft/production
- **Resolution standards**: Production ≥1920×1080, Draft ≥1280×720

### Discovery and Integration

The guidance system is integrated into agent workflows through:

1. **Knowledge document** at `.samourai/docai/knowledge/blender/camera-render-reference.md`
2. **Agent instructions** reference the knowledge doc:
   - `.opencode/agent/coder.md` — Blender camera & render operations section
   - `.opencode/agent/designer.md` — Blender scene composition reference section
3. **Scene review checklist** includes measurable camera/render quality criteria

### Override Policy

All defaults follow a **"defaults + documented override"** pattern:
- Agents apply defaults from the knowledge document first
- Project-specific overrides must be explicitly documented in project context
- Undocumented deviations are treated as validation failures during review

## Scope and Boundaries

### In Scope

- Technical camera setup (focal length, positioning, sensor, clipping)
- Render quality configuration (engine, samples, denoiser, resolution)
- Deterministic defaults per scene type
- Measurable validation criteria

### Out of Scope

- Artistic composition guidance (rule of thirds, color theory, lighting mood)
- Per-project customization (handled via existing project-profile mechanism)
- Animation-specific camera work (follow paths, camera shake, keyframed settings)
- GPU/hardware-specific optimization

## Version Coverage

All defaults are tagged for **Blender 4.x** compatibility.

A maintenance procedure is documented in the knowledge base for updates when new Blender major versions are released.

## Validation and Quality Gates

The scene review checklist enforces:

- Focal length within ±10mm of scene-type preset (or documented override)
- Camera distance consistent with focal_factor heuristic (±15% tolerance)
- Clipping planes match scene-type profile
- Render engine matches decision tree
- Sample count meets tier minimums
- Denoiser enabled for draft/production with required passes
- Output resolution meets tier minimums

## Architecture Notes

This is a **documentation-layer feature** of the agent framework:
- No MCP tool modifications
- No Blender Python code changes
- No runtime tooling changes

The knowledge document serves as the single source of truth for defaults, with agent instructions providing the discovery/linkage layer.

## References

- Knowledge Base: [camera-render-reference.md](../../knowledge/blender/camera-render-reference.md)
- Change Specification: [chg-GH-1-spec.md](../../changes/2026-05/2026-05-04--GH-1--blender-camera-render-knowledge/chg-GH-1-spec.md)
- Agent Instructions: [coder.md](../../../.opencode/agent/coder.md), [designer.md](../../../.opencode/agent/designer.md)
- Review Checklist: [scene-review-checklist.md](../../../blueprints/scene-review/scene-review-checklist.md)

## Maintenance

**Review Trigger**: Update required when Blender major version changes (e.g., 4.x → 5.x)

**Ownership**: TBD (tracked as open question in GH-1 artifacts)

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | doc-syncer | Initial system spec reconciling GH-1 implementation |
