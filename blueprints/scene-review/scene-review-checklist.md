# Scene Review Checklist

## Geometry Quality

- [ ] Topology is clean and intentional for target use (realtime/cinematic).
- [ ] Scale, transforms, and scene units are consistent.
- [ ] No obvious non-manifold geometry or shading artifacts.

## Material Completeness

- [ ] All visible assets have assigned and named materials.
- [ ] Texture paths resolve correctly (no missing maps).
- [ ] Shader complexity is appropriate for render target.

## Lighting Setup

- [ ] Lighting supports the artistic intent and readability.
- [ ] Exposure and contrast are controlled across key shots.
- [ ] Volumetrics, shadows, and GI settings are coherent.

## Render Optimization

- [ ] Render settings are documented (engine, samples, denoise).
- [ ] Heavy modifiers/simulations are optimized or baked when needed.
- [ ] Output resolution, frame range, and format are aligned with delivery targets.

## Camera & Render Quality (Blender 4.x)

- [ ] Scene type is identified and the matching camera/render profile is referenced from `.samourai/docai/knowledge/blender/camera-render-reference.md`.
- [ ] Focal length is within ±10 mm of the scene-type preset; otherwise an explicit documented override exists.
- [ ] Camera distance follows `camera_distance = subject_bounding_box_diagonal × focal_factor` for the selected scene type (tolerance ±15%); otherwise an explicit documented override exists.
- [ ] Clipping planes match the selected scene-type defaults (standard, product/macro, or architectural exterior); otherwise an explicit documented override exists.
- [ ] Render engine matches the decision tree outcome (Cycles or EEVEE) for the scene requirements.
- [ ] Sample count meets minimum tier thresholds: preview ≥ 64, draft ≥ 128, production ≥ 256.
- [ ] Draft/production renders have OIDN denoiser enabled with required passes (combined + albedo + normal).
- [ ] Output resolution meets minimum tier thresholds: draft ≥ 1280×720, production ≥ 1920×1080.

## Animation Correctness (if applicable)

- [ ] Keyframes interpolate as intended; no accidental spikes.
- [ ] Constraints, parenting, and rigs evaluate correctly.
- [ ] Playback is stable at target FPS for review.

## Scene Safety and Maintainability

- [ ] No unlicensed or unknown-source assets were introduced.
- [ ] External references are documented and portable.
- [ ] Scene structure (collections/naming) remains clear.

## Decision

```text
Decision: approve | request_changes | comment
Risks:
Validation verified:
Remaining actions:
```
