---
name: verdict-decision
description: Use when evaluating Blender scene delivery readiness and producing a GO/NO-GO decision based on validation gates
---

# Blender Scene Verdict Decision

## Overview

Evaluate Blender scene readiness by aggregating quality signals across the production lifecycle. Produce a definitive GO/NO-GO verdict based on hard gates (must pass) and soft gates (advisory).

## Objective

Provide an evidence-based, deterministic verdict on whether a scene package is ready for review, handoff, and delivery.

## Inputs

- workItemRef to locate change artifacts (required)
- PM notes with phase completion status
- Validation gate results (scene checks, render checks, export checks)
- Review status and findings

## Outputs

- Structured verdict report with gate evaluations
- Risk assessment
- Required actions (if NO-GO)

## Steps

1. **Collect evidence** — Read PM notes, review reports, validation logs
2. **Evaluate hard gates** — Scene integrity, required renders, export validity, critical findings, spec compliance
3. **Evaluate soft gates** — Naming conventions, optimization targets, documentation completeness
4. **Assess risk** — Aggregate gate results into risk level
5. **Render verdict** — GO (all hard gates pass) or NO-GO (any hard gate fails)
6. **List actions** — Required remediation for NO-GO verdict

## Output Format

See verdict agent output format (gate table + risk assessment + verdict).

## Constraints

- Never issue GO if any hard gate fails
- Soft gate failures produce GO with warnings
- Same inputs must produce same verdict (deterministic)
- Verdict is advisory — human makes the final call

## Acceptance Criteria

- All hard gates are evaluated with evidence
- Verdict is clearly stated (GO or NO-GO)
- NO-GO includes specific required actions
- Risk level is justified by gate results
