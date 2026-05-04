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
