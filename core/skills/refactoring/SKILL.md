---
name: refactoring
description: Use when planning or executing Blender scene optimization to improve quality and performance while preserving visual intent
---

# Blender Scene Optimization

## Overview

Plan and execute safe, incremental Blender optimization. Every transformation preserves intended look/behavior, verified by validations and renders. Follows the principle: make the change easy, then make the easy change.

## Objective

Improve scene quality (readability, maintainability, render performance) through systematic, validation-verified transformations without changing intended artistic outcome.

## Inputs

- Target scene or asset scope (collections, objects, materials, scripts)
- Optimization goal (optional): "reduce topology complexity", "consolidate materials", "simplify hierarchy"
- Constraints (optional): look to preserve, exports/contracts to keep stable

## Outputs

- Refactoring plan with ordered transformations
- Before/after comparison
- Validation/render verification results for each step

## Steps

1. **Baseline** — Run relevant validations/renders; must pass before starting
2. **Analyze** — Identify scene smells: heavy topology, duplicate materials, cluttered hierarchy
3. **Plan** — Order transformations from lowest to highest risk
4. **Execute** — Apply one transformation at a time
5. **Verify** — Run validations/renders after each transformation
6. **Report** — Summarize changes, metric improvements, risk assessment

## Output Format

```markdown
## Blender Optimization Plan

**Target**: <scene/collection/asset>
**Goal**: <what improves>
**Baseline validations**: ✅ All passing (N/N)

### Transformations
1. [LOW RISK] Merge duplicate materials `MAT_Wall_A/B` — 2 slots → 1 shared material
2. [LOW RISK] Simplify non-visible topology in `PROP_Crate_01` — 12k tris → 3k tris
3. [MEDIUM RISK] Reorganize collection hierarchy for export sets — clearer dependency flow
```

## Constraints

- NEVER optimize without passing validation baseline
- One transformation per commit (atomic, reversible)
- If no validations exist, write characterization checks FIRST
- Preserve output/export contracts unless explicitly changing them
- When in doubt, prefer the smaller, safer optimization

## Acceptance Criteria

- All validations pass before AND after optimization
- Each transformation is atomic and independently reversible
- No unintended visual/behavior changes introduced
- Scene performance/maintainability metrics improve measurably
