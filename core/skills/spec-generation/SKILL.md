---
name: spec-generation
description: Use when generating or refining Blender scene specifications from creative briefs and production requirements
---

# Blender Scene Spec Generation

## Overview

Generate comprehensive, implementation-agnostic Blender scene specifications from production briefs, storyboard notes, and art direction. Ensure the scene spec is complete, consistent, and ready to drive execution planning.

## Objective

Produce a canonical `chg-<workItemRef>-spec.md` that serves as the single source of truth for what the Blender scene must achieve, without prescribing exact implementation steps.

## Inputs

- Creative brief, storyboard text, or ticket content (required)
- PM summary and production constraints (required)
- Existing scene/system documentation (`.samourai/docai/spec/**`) for continuity
- Change spec template (`core/templates/change-spec-template.md`)

## Outputs

- Complete scene specification file following the change spec template
- Traceable acceptance criteria linked to creative and delivery requirements
- Explicit scope boundaries (goals and non-goals)
- Risk assessment and dependency list (assets, plugins, render capacity)

## Steps

1. **Gather context** — Read brief, references, PM summary, existing scene notes
2. **Review current scene baseline** — Existing assets, naming conventions, render pipeline constraints
3. **Define scene objective** — What visual/narrative outcome is required
4. **Set goals** — Measurable outcomes (composition readability, mood targets, render output)
5. **Define scope** — What scene elements are in/out (objects, materials, animation, shots)
6. **Write acceptance criteria** — Specific, testable, non-overlapping criteria
7. **Identify risks** — Asset readiness, render times, simulation stability, plugin reliance
8. **List dependencies** — Required assets, HDRIs, add-ons, export formats, external references
9. **Define DoD** — What done means beyond AC (documentation, validation renders, export checks)
10. **Self-review** — Ensure ACs are testable and visual intent is unambiguous

## Output Format

Follow `core/templates/change-spec-template.md` structure:
- Scene Goal / Visual Intent
- Scope / Non-goals
- Acceptance Criteria (numbered, testable)
- Definition of Done
- Risks / Edge cases
- Dependencies

## Constraints

- No low-level implementation directives (no exact node graph scripts or modeling micro-steps)
- Every AC must be independently testable
- Non-goals only where genuine ambiguity exists
- Information stated once, in one section (no duplication)

## Examples

**Good AC**: "Hero object uses PBR material with visible roughness breakup and no texture stretching at 1080p close-up"
**Bad AC**: "Materials should look good" (not testable, not specific)

## Acceptance Criteria

- Spec follows the canonical template structure
- Every brief requirement maps to at least one AC
- No AC is a duplicate or subset of another
- Risks section addresses identified edge cases
- Spec is implementation-agnostic and production-ready for Blender planning
