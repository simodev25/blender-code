---
name: documentation-generation
description: Use when generating or updating Blender scene, asset, pipeline, and technical documentation
---

# Blender Documentation Generation

## Overview

Generate clear, accurate, and maintainable Blender production documentation. Covers scene specs, asset docs, automation script docs, render/export guides, and operational runbooks. Documentation is always derived from actual project artifacts — never invented.

## Objective

Produce documentation that is accurate (matches scene/scripts), complete (covers required interfaces/workflows), and useful (answers artist/TD questions).

## Inputs

- Scene files, asset libraries, or scripts to document
- Existing documentation to update (if any)
- Documentation template (from `core/templates/`)
- Target audience: artists / technical artists / pipeline engineers / reviewers

## Outputs

- Generated or updated documentation files
- Coverage report (what is documented vs what needs documentation)

## Steps

1. **Audit existing docs** — What exists, what is outdated, what is missing
2. **Analyze source artifacts** — Read scenes/scripts to understand behavior, contracts, outputs
3. **Cross-reference** — Verify docs against current scene/script reality
4. **Generate/update** — Write docs following templates and conventions
5. **Verify accuracy** — Every statement matches current project behavior
6. **Self-review** — Is it clear? Complete? Would a new artist/TD understand it?

## Output Format

Follow project documentation conventions and templates:
- Feature specs → `core/templates/feature-spec-template.md`
- Test specs → `core/templates/test-spec-template.md`
- System docs → `.samourai/docai/spec/**`

## Constraints

- Never invent behavior — document only what scenes/scripts actually do
- Use existing templates and naming conventions
- Mark uncertain areas with TODO rather than guessing
- Keep documentation DRY — link rather than duplicate

## Acceptance Criteria

- Documentation matches current scene/script behavior
- All public production interfaces (asset inputs, outputs, exports) are documented
- Examples/checklists are executable and correct
- No orphan references to deleted/renamed assets or workflows
