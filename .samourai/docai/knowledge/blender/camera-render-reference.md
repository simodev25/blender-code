---
id: KB-blender-camera-render
status: Current
created: 2026-05-04
last_updated: 2026-05-04
blender_version: 4.x
owners: [engineering]
labels: [blender, camera, render, knowledge-base]
links:
  related_changes: ["GH-1"]
  feature_spec: ../../spec/features/feature-agent-blender-guidance.md
  guide: ../../guides/using-blender-knowledge-base.md
summary: >
  Deterministic camera and render defaults for Blender 4.x scene setup.
  Defines focal length presets, positioning heuristics, sensor/clipping defaults,
  render engine rules, quality tiers, and validation standards.
---

# Blender Camera & Render Reference (Blender 4.x)

## Purpose and scope

This document defines deterministic camera and render defaults for Blender 4.x scene setup.
Use these values as defaults, then apply documented overrides when project requirements demand it.

## Defaults + documented override policy

- Apply defaults from this document first.
- If a project needs a non-default value, record the override in project context (brief, task note, or project-profile).
- Review checklists treat undocumented deviations as failures.

## Camera defaults

### Focal length presets and positioning factors (Blender 4.x)

Formula: `camera_distance = subject_bounding_box_diagonal × focal_factor`

| Scene type | Focal length (mm) | Focal factor | Elevation default | Rationale |
|---|---:|---:|---|---|
| Product visualization | 85 | 2.5 | 15° to 30° above horizon | Reduces perspective distortion and keeps product proportions natural. |
| Architectural exterior | 24 | 3.0 | Eye-level ± 10° | Wide framing captures facade while keeping perspective controlled. |
| Portrait close-up | 85 | 2.0 | Eye-level | Flattering compression and subject separation. |
| Portrait environmental | 50 | 2.5 | Eye-level | Preserves context while keeping natural perspective. |
| Environment / landscape | 28 | 4.0 | Slight downward tilt (0° to -10°) | Broad scene coverage with stable perspective. |
| Macro / close-up | 100 | 1.5 | 10° to 20° above horizon | Maintains working distance and minimizes lens-induced distortion. |

Fallback rule for ambiguous portrait tasks: if framing is unspecified and task says only "portrait", default to **Portrait close-up (85 mm)**.

### Sensor and clipping defaults (Blender 4.x)

| Configuration | Sensor size | Clip start | Clip end | Use when |
|---|---|---:|---:|---|
| Standard scene | 36 mm × 24 mm | 0.1 m | 1000 m | General scenes and mixed scale environments. |
| Product / macro | 36 mm × 24 mm | 0.001 m | 10 m | Small subjects, tabletop, close inspection. |
| Architectural exterior | 36 mm × 24 mm | 1 m | 10000 m | Large-scale exteriors and long-view framing. |

## Render defaults

### Render engine decision tree (Blender 4.x)

1. If scene requires physically accurate GI, caustics, or SSS fidelity → **Cycles**.
2. Else if scene is deadline-critical preview, real-time iteration, or stylized output with acceptable approximation → **EEVEE**.
3. If uncertain, choose **Cycles** for final-quality delivery and **EEVEE** for iterative previews.

### Quality tiers and sampling (Blender 4.x)

| Quality tier | Cycles samples | EEVEE guidance | Adaptive sampling | Validation rule |
|---|---:|---|---|---|
| Preview | 64 | Fast one-frame iteration | Optional | Samples must be `>= 64`. |
| Draft | 128 | AO enabled for readability | Recommended | Samples must be `>= 128`. |
| Production | 256 to 512 | Full post-processing stack | Required | Samples must be `>= 256`. |

Any sample value below tier minimum is a validation failure.

### Denoiser defaults (Blender 4.x)

| Tier | Denoiser | Required passes | Validation rule |
|---|---|---|---|
| Preview | OpenImageDenoise (OIDN) optional | Combined recommended | Optional for speed-focused previews. |
| Draft | OpenImageDenoise (OIDN) required | Combined + Albedo + Normal | Denoiser OFF is a validation failure. |
| Production | OpenImageDenoise (OIDN) required | Combined + Albedo + Normal | Denoiser OFF is a validation failure. |

### Resolution standards (Blender 4.x)

| Quality tier | Minimum resolution | Guidance | Validation rule |
|---|---|---|---|
| Preview | Flexible | Prefer 50% render scale during iteration | Use for non-deliverable preview only. |
| Draft | 1280 × 720 | Baseline review exports | Below 1280 × 720 is a validation failure. |
| Production | 1920 × 1080 | Minimum deliverable baseline | Below 1920 × 1080 is a validation failure. |

## Checklist alignment

The scene review checklist should validate:

- Focal length within ±10 mm of scene-type preset, or documented override.
- Camera distance consistent with the `focal_factor` heuristic, or documented override.
- Clipping planes match scene-type defaults, or documented override.
- Render engine matches decision tree conditions.
- Samples, denoiser, and resolution meet tier minimums.

## How to update for new Blender major versions

Review trigger: perform a full review when moving from Blender 4.x to any new major version.

Update procedure:

1. Re-validate focal lengths, focal factors, clipping defaults, engine rules, sample tiers, denoiser behavior, and resolution baselines against official Blender docs/release notes.
2. Update all defaults tables and change every version label from `Blender 4.x` to the new target (for example `Blender 5.x`).
3. Re-check agent links (`.opencode/agent/coder.md`, `.opencode/agent/designer.md`) and checklist thresholds for consistency.
4. Run checklist self-tests for known fail cases (focal deviation > 10 mm, production samples < 256).
5. Record decisions and rationale in the active change folder artifacts.

Ownership (OQ-1): **TBD — assign a maintainer in a follow-up decision**.
