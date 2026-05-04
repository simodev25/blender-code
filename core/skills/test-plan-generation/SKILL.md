---
name: test-plan-generation
description: Use when generating Blender scene validation plans with traceability to acceptance criteria and scene specifications
---

# Blender Validation Plan Generation

## Overview

Generate comprehensive Blender validation plans ensuring every acceptance criterion has verification coverage. Establish traceability from scene requirements through validation checks to final outputs.

## Objective

Produce a `chg-<workItemRef>-test-plan.md` with validation strategy, check matrix, and full traceability to scene specification acceptance criteria.

## Inputs

- Change specification (`chg-<workItemRef>-spec.md`) — required
- Production validation strategy (`.samourai/core/governance/conventions/testing-strategy.md`) — if available
- Test plan template (`core/templates/test-plan-template.md`)
- Existing Blender validation scripts/patterns in the codebase

## Outputs

- Complete validation plan with strategy, checks, and traceability matrix
- Coverage analysis (which AC are covered, which need attention)
- Data/setup requirements (assets, HDRIs, cache states, render presets)

## Steps

1. **Read specification** — Extract all scene AC and edge cases
2. **Review validation strategy** — Align with project Blender conventions
3. **Determine validation levels** — Scene integrity, lookdev/material, lighting/camera, render/export
4. **Design validation cases** — Positive, negative, boundary checks for each AC
5. **Build traceability matrix** — AC → validation case mapping
6. **Identify setup requirements** — Required assets, add-ons, caches, references
7. **Define manual verification** — Artistic checks that need human review
8. **Self-review** — Every AC has ≥1 validation case and every case maps back to an AC

## Output Format

Follow `core/templates/test-plan-template.md`:
- Validation Strategy (levels, tools, approach)
- Validation Cases Matrix (AC → checks with expected results)
- Traceability Matrix (AC ↔ validation case cross-reference)
- Data/Asset Setup Notes
- Manual Visual Verification Checklist

## Constraints

- Every AC must have at least one test case
- Validation cases must include both positive and negative scenarios
- Do not write full implementation code — describe validation procedures and commands
- Mark any AC that cannot be validated with current infrastructure as TODO

## Examples

**AC**: "Hero material shows no UV stretching in close-up render"
**Validation cases**:
- VC-1: Render close-up at target focal length and inspect checker distortion (positive)
- VC-2: Intentionally apply wrong UV scale and verify distortion is detectable (negative)
- VC-3: Re-run after topology adjustments to confirm no regression

## Acceptance Criteria

- 100% AC coverage in traceability matrix (or explicit TODO with reason)
- Every validation case has expected result defined
- Negative validation cases exist for major failure scenarios in spec
- Validation strategy aligns with Blender project conventions
