---
name: user-story-analysis
description: Use when analyzing Blender production briefs for completeness, consistency, and readiness before scene specification
---

# Blender Brief Analysis

## Overview

Systematically analyze Blender production briefs to ensure they are complete, consistent, testable, and ready for scene specification. Identify gaps, ambiguities, and missing acceptance criteria before production starts.

## Objective

Transform raw or incomplete creative briefs into well-structured, actionable scene requirements with clear acceptance criteria, identified risks, and explicit scope boundaries.

## Inputs

- Blender brief text (title, concept, constraints, acceptance notes)
- Related ticket/sequence/shot context (optional)
- Existing system/scene spec for cross-referencing (optional: `.samourai/docai/spec/**`)

## Outputs

- Structured analysis report with completeness score
- List of missing or ambiguous elements
- Suggested scene acceptance criteria (if missing)
- Questions for the art lead / producer
- Risk and dependency assessment

## Steps

1. **Parse the brief** — Extract concept, mood, deliverables, timeline
2. **Assess completeness** — Check for: object list, materials, lighting, camera, animation, render/export specs
3. **Evaluate acceptance criteria** — Are they specific, measurable, and testable in Blender output?
4. **Cross-reference** — Compare with existing specs and sequence continuity constraints
5. **Identify edge cases** — Missing assets, heavy sims, inconsistent scale, unsupported formats
6. **Extract technical requirements** — Render engine, frame rate, resolution, color management, performance limits
7. **Generate questions** — Specific, actionable questions for unclear artistic/technical points
8. **Produce report** — Structured output with score, findings, and recommendations

## Output Format

```markdown
## Blender Brief Analysis

**Brief**: <reference> — <title>
**Completeness**: X/10

### Structure
- Scene objective: ✅ / ❌
- Visual style target: ✅ / ❌
- Delivery output target: ✅ / ❌

### Production Requirements Assessment
| Area | Defined | Testable | Issues |
|------|---------|----------|--------|
| Objects/Assets | ✅ | ✅ | Missing secondary prop list |
| Materials | ⚠️ | ⚠️ | No texture resolution targets |
| Lighting | ✅ | ✅ | HDRI source not specified |
| Camera | ⚠️ | ⚠️ | Lens/focal length ambiguous |
| Animation | ❌ | ❌ | Timeline undefined |
| Render/Export | ✅ | ✅ | Codec decision pending |

### Acceptance Criteria Assessment
| AC # | Text | Testable | Complete | Issues |
|------|------|----------|----------|--------|
| 1 | ... | ✅ | ⚠️ | Missing frame-range boundary |

### Missing Elements
1. <what is missing and why it matters>

### Questions for Art Lead / Producer
1. <specific question>

### Suggested Improvements
1. <concrete suggestion>

### Verdict
READY / NEEDS REFINEMENT / BLOCKED
```

## Constraints

- Never invent requirements — only surface what is missing or ambiguous
- Always cross-reference against existing scene/system specification when available
- Questions must be specific enough for art/production stakeholders to answer quickly
- Do not prescribe implementation details — stay requirement-focused

## Examples

**Input**: "Create a cinematic warehouse shot with dramatic mood"
**Output flags**: Missing object list, no material specs, undefined key/fill/rim strategy, no camera lens/fps/frame range, no render output format.

## Acceptance Criteria

- Every analyzed story has a completeness score
- All missing critical production criteria are identified
- Questions are specific and actionable (not "please clarify")
- Cross-reference with scene/system specs is performed when available
