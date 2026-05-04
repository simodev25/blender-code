---
name: requesting-code-review
description: Use when completing Blender scene tasks, implementing major scene changes, or before delivery to verify work meets requirements
---

# Requesting Scene Review

Dispatch `superpowers:code-reviewer` (as scene reviewer) to catch scene/script issues before they cascade. Provide precise context focused on Blender outputs and validation evidence.

**Core principle:** Review early, review often.

## Inputs

- Scope of recently completed Blender work to review
- Requirements/spec/plan context defining expected scene behavior
- Comparison range for review (`BASE_SHA` and `HEAD_SHA`)
- Any known risk areas to prioritize (render, export, rigging, performance)

## Outputs

- A dispatched code-reviewer request with complete, focused context
- Structured review findings categorized by severity
- Action list for fixes, follow-ups, or justified pushback

## Output Format

- Review request payload including implementation summary, requirements, and SHA range
- Review response summary grouped by Critical / Important / Minor with disposition

## When to Request Review

**Mandatory:**
- After each major Blender task in subagent-driven development
- After completing major scene milestone
- Before merge to main

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex scene/script bug

## How to Request

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch code-reviewer subagent:**

Use Task tool with superpowers:code-reviewer type, fill template at `code-reviewer.md`

**Placeholders:**
- `{WHAT_WAS_IMPLEMENTED}` - What you just built
- `{PLAN_OR_REQUIREMENTS}` - What it should do
- `{BASE_SHA}` - Starting commit
- `{HEAD_SHA}` - Ending commit
- `{DESCRIPTION}` - Brief summary

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if reviewer is wrong (with reasoning)

## Example

```
[Just completed Task 2: Build hero shot lighting pass]

You: Let me request scene review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch superpowers:code-reviewer subagent]
  WHAT_WAS_IMPLEMENTED: Hero lighting rig + key/fill/rim setup + validation checks
  PLAN_OR_REQUIREMENTS: Task 2 from docs/blender/plans/scene-delivery-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: Added cinematic lighting pass and render validation for shot readability

[Subagent returns]:
  Strengths: Clear mood execution, stable rig setup, reproducible validation
  Issues:
    Important: Fill intensity clips highlights in frame 118-126
    Minor: Inconsistent naming on helper empties
  Assessment: Ready to proceed

You: [Fix fill intensity clipping]
[Continue to Task 3]
```

## Integration with Workflows

**Subagent-Driven Development:**
- Review after EACH task
- Catch issues before they compound
- Fix before moving to next task

**Executing Plans:**
- Review after each batch (3 tasks)
- Get feedback, apply, continue

**Ad-Hoc Development:**
- Review before merge
- Review when stuck

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**
- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification

See template at: requesting-code-review/code-reviewer.md

## Acceptance Criteria

- Review was requested at a required checkpoint (task/feature/pre-merge) or justified optional point
- Request included explicit scope, requirements context, and correct commit range
- Returned findings were triaged by severity and acted on before proceeding
- Any disagreement with feedback is documented with concrete technical evidence
