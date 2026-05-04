---
name: tdd-orchestrator
description: "Use when implementing Blender scene features or bugfixes in /run-plan — enforce validation-first red-green-refactor cycles and coordinate agents before scene/script production changes."
---

# Validation-First Orchestrator (Blender)

Enforce validation-first discipline in the Samourai pipeline for Blender production work. Guarantee RED → GREEN → REFACTOR cycles and coordinate scene validation activities against `chg-<workItemRef>-test-plan.md`.

<HARD-GATE>
Never create production scene/script changes before a failing validation exists for the targeted behavior.
</HARD-GATE>

## Inputs

- Active `workItemRef` and implementation tasks
- Validation plan (`chg-<workItemRef>-test-plan.md`)
- Impacted scene/script context and expected behavior
- RED/GREEN verification evidence for each cycle

## Outputs

- Validation-first cycle logs per task (RED → GREEN → REFACTOR)
- Validations added/updated before scene/script implementation
- Evidence package (passing checks, regressions avoided)

## Output Format

- Per-task cycle journal: failing check, minimal fix, refactor, pass evidence
- Final task status: DONE | BLOCKED with validation evidence

## Activation in Samourai

Activate automatically during:
- `/run-plan <workItemRef>` implementation phases
- `/check-fix` remediation for failed validations
- Any `@coder` task that changes production scene/script behavior

## Mandatory Cycle

For each implementation task:

1. **RED** — write failing validation and verify failure reason
2. **GREEN** — apply minimal scene/script change to pass
3. **REFACTOR** — optimize without breaking green state

Never skip RED. Never merge steps.

## Integration with Plan

Read `chg-<workItemRef>-test-plan.md` before implementation:

1. Map task → validation cases
2. Execute RED first
3. Implement minimal GREEN change
4. REFACTOR while preserving green
5. Commit validations + implementation together

If validation plan is missing/incomplete, escalate to `@pm` before proceeding.

## Validation Levels

- **Scene integrity checks** (naming, hierarchy, required collections)
- **Material/lookdev checks** (assigned materials, UV validity, shader constraints)
- **Lighting/camera checks** (required rigs, lens/frame range constraints)
- **Render/export checks** (output format, render success, export schema validity)

Use fastest validation level that proves the requirement.

## Anti-Patterns to Catch

- Test-after behavior (scene changed before RED)
- Tautological validations (checks that cannot fail)
- Brittle validations tied to transient internals
- Oversized fixtures with unclear purpose
- Slow loop for checks that should be lightweight

## Completion Signals per Cycle

- [ ] RED validation exists and failed for expected reason
- [ ] GREEN change is minimal and validated
- [ ] REFACTOR retained green status
- [ ] Relevant validation coverage improved or maintained
- [ ] Commit includes both validation and implementation

## Coordination with Samourai Agents

| Agent | Role |
|---|---|
| `@test-plan-writer` | Defines validation coverage expectations |
| `@coder` | Executes validation-first cycle per task |
| `@reviewer` | Verifies RED preceded GREEN |
| `@runner` | Runs broader validation gates |
| `@fixer` | Repairs failing checks using root-cause process |

## Acceptance Criteria

- Each implementation task starts with verified RED validation
- GREEN changes are minimal and directly linked to RED intent
- REFACTOR preserves passing validations and avoids regressions
- Evidence (validation output + commit trace) is recorded per cycle
