---
name: systematic-debugging
description: Use when encountering Blender script errors, render failures, modifier issues, rig/driver bugs, or unexpected scene behavior, before proposing fixes
---

# Systematic Blender Debugging

## Overview

Random Blender fixes create more breakage (materials, drivers, exports, renders).

**Core principle:** ALWAYS identify root cause before applying fixes. Symptom patching is failure.

## Inputs

- Reproducible failure signal (traceback, failed render, broken modifier, wrong animation behavior)
- Execution context (Blender version, render engine, add-ons, recent changes)
- Available logs/screenshots/console output
- Safety constraints for investigation (no destructive scene edits without backup)

## Outputs

- Root-cause hypothesis validated (or rejected) with evidence
- Minimal targeted fix tied to root cause
- Verification artifacts proving issue resolution and no regression

## Output Format

- Investigation log by phase: evidence, hypotheses, outcomes
- Final resolution summary: root cause, fix applied, verification commands/results

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If Phase 1 is incomplete, do not propose fixes.

## When to Use

Use for ANY Blender technical issue:
- Python/bpy script exceptions
- Render failures (black frames, missing textures, crashes)
- Modifier stack problems (unexpected deformation/order issues)
- Driver/rig evaluation bugs
- Export failures (FBX/GLTF/USD mismatch)
- Simulation instability

## The Four Phases

### Phase 1: Root Cause Investigation

1. **Read errors fully**
   - Python traceback, operator warnings, console logs
   - Note file paths, line numbers, object names, frame numbers

2. **Reproduce consistently**
   - Exact steps: file, frame, engine, mode, operator sequence
   - If not reproducible, gather more evidence before touching anything

3. **Check recent changes**
   - New add-ons, driver edits, modifier reorder, material node edits, render setting changes

4. **Trace data flow across Blender boundaries**
   - Scene data → depsgraph evaluation → viewport/render/export
   - Confirm where expected state diverges

5. **Capture diagnostics**
   - Minimal debug logs, object state dumps, frame checkpoints

### Phase 2: Pattern Analysis

1. **Find working references**
   - Similar scenes/assets/scripts where behavior works

2. **Compare complete setups**
   - Object transforms, modifier order, driver variables, node graphs, render settings

3. **List all differences**
   - Do not discard "small" differences prematurely

4. **Understand dependencies**
   - Add-ons, linked libraries, constraints, naming assumptions, frame ranges

### Phase 3: Hypothesis and Testing

1. **Form one explicit hypothesis**
   - "I think X is failing because Y evidence"

2. **Test minimally**
   - Change one variable at a time (single modifier order, one driver expression, one render setting)

3. **Verify**
   - Works? proceed to implementation
   - Fails? new hypothesis, do not stack random fixes

4. **If uncertain, say so**
   - Ask for more context rather than guessing

### Phase 4: Implementation

1. **Create failing validation first**
   - Repro script, targeted check, or failing render/export validation

2. **Apply one fix**
   - Address root cause only

3. **Verify fix and regression safety**
   - Re-run failing case + adjacent validations

4. **If fix fails repeatedly**
   - After 3 failed attempts, escalate architecture/pipeline discussion

## Red Flags - STOP

- "Quick tweak first"
- Multiple untracked changes before confirming cause
- Fixing symptoms (e.g., hiding object) without root cause
- Skipping reproducible validation
- Repeating guesses after multiple failed attempts

## Supporting Techniques

- `root-cause-tracing.md` — trace symptoms backward through Blender data flow
- `defense-in-depth.md` — add layered safeguards in scene/script pipelines
- `condition-based-waiting.md` — robust frame/state waiting for async Blender workflows

## Acceptance Criteria

- Root-cause investigation completed before any fix proposal
- At least one explicit hypothesis tested with minimal-change validation
- Final fix addresses root cause (not only symptom masking)
- Resolution includes reproducible verification evidence and regression checks
