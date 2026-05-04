---
name: us-from-document
description: Use when extracting Blender production briefs from documents (creative briefs, storyboards, concept descriptions, meeting notes)
---

# Extract Blender Briefs from Documents

## Overview

Extract structured Blender scene requirements from unstructured creative documents. Transform prose briefs, storyboard notes, concept-art descriptions, and meeting transcripts into production-ready brief items with acceptance criteria.

## Objective

Produce a set of actionable Blender brief entries from a source document, each with clear scene objective, visual intent, and testable acceptance criteria.

## Inputs

- Source document content (text, markdown, or pasted content from Word/PDF)
- Production context (optional): sequence, target style, technical constraints
- Existing backlog/specs (optional): to avoid duplicates

## Outputs

- List of structured Blender brief entries
- Traceability: document section → extracted scene requirement
- Questions and ambiguities requiring human clarification

## Steps

1. **Parse document** — Identify sections, visual direction cues, and production intent
2. **Extract requirements** — Capture explicit and implicit scene needs
3. **Group by scene/shot** — Cluster requirements into coherent production units
4. **Structure each brief item** — Scene objective, visual target, output expectation
5. **Define acceptance criteria** — Testable conditions for each scene requirement
6. **Cross-reference** — Check against existing briefs/specs to avoid duplicates
7. **Flag ambiguities** — Mark unclear requirements with specific questions
8. **Produce output** — Structured brief list with traceability

## Output Format

```markdown
## Extracted Blender Briefs

**Source**: <document name/reference>
**Brief items extracted**: N
**Questions pending**: M

### BRIEF-1: <title>
**Scene objective**: <what to show>
**Visual intent**: <style/mood/composition>
**Delivery target**: <still/animation/export>
**Source**: Section X, paragraph Y
**Acceptance Criteria**:
- [ ] AC-1: <testable condition>
- [ ] AC-2: <testable condition>
**Priority**: High / Medium / Low (inferred from document emphasis)

### BRIEF-2: ...

### Ambiguities
1. Section X mentions "cinematic lighting" — what reference look and contrast range are expected?
2. ...
```

## Constraints

- Never invent requirements not present in the source document
- Mark inferred requirements explicitly as "inferred from..."
- Preserve original terminology from the source document
- Flag contradictions between different document sections

## Acceptance Criteria

- Every identifiable scene requirement in the document maps to a brief item
- Each brief item follows the defined scene-objective format
- Each brief item has at least one testable acceptance criterion
- Traceability links every brief item to its source section
