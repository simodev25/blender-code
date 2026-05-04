---
id: GUIDE-blender-knowledge-usage
status: Current
created: 2026-05-04
last_updated: 2026-05-04
owners: [engineering]
audience: [agents, developers]
labels: [blender, agent-guidance, how-to]
links:
  related_changes: ["GH-1"]
  knowledge_base: ../knowledge/blender/camera-render-reference.md
  feature_spec: ../spec/features/feature-agent-blender-guidance.md
summary: >
  Guide for AI agents and developers on how to use the Blender camera and render
  knowledge base for scene setup tasks.
---

# Using the Blender Camera & Render Knowledge Base

## Purpose

This guide explains how to apply the Blender camera and render knowledge base when working with Blender scenes via MCP tools.

## When to Use This Guide

Use this knowledge base whenever you are:
- Setting up a camera for a new Blender scene
- Configuring render settings (engine, samples, denoiser, resolution)
- Reviewing a Blender scene for quality compliance
- Troubleshooting camera positioning or render quality issues

## Core Concept: Defaults + Documented Override

All guidance follows a **defaults + documented override** pattern:

1. **Apply defaults first**: Use values from the knowledge base as your starting point
2. **Override when needed**: If project requirements demand different values, document the override explicitly
3. **Validation**: Undocumented deviations are validation failures during review

## Quick Start: Camera Setup Workflow

### Step 1: Identify Scene Type

Determine which scene type applies:
- Product visualization
- Architectural exterior
- Portrait (close-up or environmental)
- Environment/landscape
- Macro/close-up

If unclear, check project context or ask. For "portrait" with no framing specified, default to **portrait close-up**.

### Step 2: Apply Camera Defaults

From the [camera-render-reference.md](../knowledge/blender/camera-render-reference.md):

1. **Focal length**: Use the preset for your scene type
2. **Camera distance**: Apply the formula:
   ```
   camera_distance = subject_bounding_box_diagonal × focal_factor
   ```
3. **Elevation**: Use the elevation default for your scene type
4. **Sensor**: 36mm × 24mm (full-frame)
5. **Clipping planes**: Choose profile (standard, product/macro, or architectural exterior)

### Step 3: Apply Render Defaults

1. **Select render engine**:
   - Cycles → for physically accurate scenes (GI, caustics, SSS)
   - EEVEE → for real-time previews or stylized output

2. **Configure quality tier** (preview, draft, or production):
   - Set minimum samples: 64 / 128 / 256+
   - Enable OIDN denoiser for draft and production
   - Set resolution to meet tier minimum

3. **Verify configuration** against validation rules in knowledge doc

## Example: Product Visualization Scene

```text
Scene type: Product visualization
Subject: Small consumer product (smartphone)
Quality tier: Production

Camera setup:
- Focal length: 85mm (preset)
- Calculate distance: bbox_diagonal × 2.5 (focal_factor)
- Elevation: 20° above horizon (within 15-30° range)
- Sensor: 36×24mm
- Clipping: near=0.001m, far=10m (product/macro profile)

Render setup:
- Engine: Cycles (accuracy-critical)
- Samples: 256 (production minimum)
- Denoiser: OIDN enabled, passes: combined + albedo + normal
- Resolution: 1920×1080 (minimum production standard)
```

## Scene Review Checklist Integration

When reviewing a Blender scene, the checklist enforces:

- ✓ Focal length within ±10mm of preset (or documented override)
- ✓ Camera distance consistent with focal_factor heuristic (±15%)
- ✓ Clipping planes match scene-type profile
- ✓ Render engine matches decision tree
- ✓ Samples meet tier minimums
- ✓ Denoiser enabled for draft/production
- ✓ Resolution meets tier minimums

## When to Document an Override

Document an override when:
- Project requirements explicitly demand different values
- Artistic direction requires deviation from technical defaults
- Scene constraints make defaults infeasible

**How to document**:
- Add note to project-profile.md, or
- Include justification in task/brief context, or
- Add comment in scene review decision section

**Do not skip documentation** — undocumented deviations fail validation.

## Version Awareness

Current defaults are for **Blender 4.x**.

If working with a different Blender version, verify compatibility in the knowledge document's version tags.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Focal length not listed for my scene type | Use the closest match and document as override; consider updating knowledge base |
| Camera too close/far after applying heuristic | Fine-tune within ±15% tolerance and document rationale |
| Preview renders still noisy | Verify samples ≥64; consider increasing to draft tier (128) |
| Production render fails validation | Check samples ≥256, OIDN enabled, resolution ≥1920×1080 |

## Maintenance and Updates

The knowledge base is versioned per Blender major release.

If you encounter outdated defaults or need coverage for new scene types, coordinate with the knowledge base maintainer (see [camera-render-reference.md](../knowledge/blender/camera-render-reference.md) for ownership info).

## References

- **Knowledge Base**: [camera-render-reference.md](../knowledge/blender/camera-render-reference.md) — canonical defaults
- **Feature Spec**: [feature-agent-blender-guidance.md](../spec/features/feature-agent-blender-guidance.md) — system behavior
- **Agent Instructions**: `.opencode/agent/coder.md`, `.opencode/agent/designer.md` — integration points
- **Scene Review Checklist**: `blueprints/scene-review/scene-review-checklist.md` — validation criteria

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | doc-syncer | Initial guide reconciling GH-1 implementation |
