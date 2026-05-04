---
name: test-driven-development
description: Use when implementing Blender scene features or fixes, before creating scene content or automation scripts
---

# Validation-First Blender Development

## Overview

Write the validation first. Watch it fail. Apply minimal scene/script changes to pass.

**Core principle:** If you didn't observe the validation fail first, you don't know if it validates the right thing.

## Inputs

- Scene requirement, bug report, or behavior change to implement
- Target .blend/script area and relevant existing validation checks
- Validation tooling commands for the repository
- Constraints or acceptance expectations from spec/plan

## Outputs

- Failing validation checks that define expected behavior before implementation
- Minimal scene/script changes that make validations pass
- Verification evidence across RED, GREEN, and post-refactor states

## Output Format

- Cycle log per behavior: RED evidence, GREEN evidence, refactor/optimization note
- Final verification summary: validations run, pass/fail counts, remaining gaps

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

**Always:**
- New scene features
- Blender bug fixes
- Scene/script refactoring
- Behavior changes in rigs, materials, exports, or renders

**Exceptions (ask your human partner):**
- Throwaway previs experiments
- Generated disposable caches
- Non-production scratch files

Thinking "skip this just once"? Stop. That's rationalization.

## The Iron Law

```
NO SCENE/SCRIPT PRODUCTION CHANGE WITHOUT A FAILING VALIDATION FIRST
```

Made implementation changes before RED? Revert and start over.

## Red-Green-Refactor

```dot
digraph validation_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing validation", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal scene/script change", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED - Write Failing Validation

Write one minimal validation that proves expected behavior.

<Good>
```python
def test_scene_contains_required_collection(blend_session):
    collections = [c.name for c in blend_session.data.collections]
    assert "ENV_HeroSet" in collections
```
Clear name, validates one real behavior.
</Good>

<Bad>
```python
def test_scene_ok():
    assert True
```
Vague and validates nothing.
</Bad>

**Requirements:**
- One behavior
- Clear name
- Real scene/script behavior (avoid artificial stubs unless unavoidable)

### Verify RED - Watch It Fail

**MANDATORY. Never skip.**

```bash
python -m pytest tests/blender/test_scene_validations.py::test_scene_contains_required_collection -v
```

Confirm:
- Validation fails (not harness errors)
- Failure message is expected
- Fails because behavior is missing (not typo/setup issue)

### GREEN - Minimal Change

Apply the smallest scene/script change to pass.

<Good>
```python
def ensure_required_collections(blend_session):
    if "ENV_HeroSet" not in blend_session.data.collections:
        blend_session.data.collections.new("ENV_HeroSet")
```
Just enough to pass.
</Good>

<Bad>
```python
def ensure_required_collections(blend_session):
    # also rebuild hierarchy, remap materials, regenerate lights
    pass
```
Over-engineered for current requirement.
</Bad>

Don't add unrelated assets, hierarchy rewrites, or broad cleanup beyond the validation intent.

### Verify GREEN - Watch It Pass

**MANDATORY.**

```bash
python -m pytest tests/blender/test_scene_validations.py::test_scene_contains_required_collection -v
```

Confirm:
- Validation passes
- Other relevant validations still pass
- Output is clean (no unexpected warnings/errors)

### REFACTOR - Optimize

After GREEN only:
- Remove duplication
- Improve naming for scene/script readability
- Extract reusable helpers

Keep validations green. Do not add new behavior.

### Repeat

Write next failing validation for next requirement.

## Good Validations

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One behavior per check | `test_scene_and_render_and_export_everything` |
| **Clear** | Name describes behavior | `test1` |
| **Shows intent** | Validates deliverable behavior | Validates internals only |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll validate after" | Passing immediately proves nothing. |
| "I checked it manually in viewport" | Ad-hoc checks are not reproducible. |
| "Too simple to validate" | Simple scenes fail too. |
| "I already changed it" | Revert and run RED first. |

## Example: Blender Bug Fix

**Bug:** Export succeeds even when required collection is missing.

**RED**
```python
def test_export_fails_without_required_collection(export_validator):
    result = export_validator.validate(required_collection="ENV_HeroSet")
    assert result.ok is False
```

**Verify RED**
```bash
$ python -m pytest tests/blender/test_export_validation.py -v
FAIL: required collection ENV_HeroSet missing
```

**GREEN**
```python
def validate_required_collection(data, required_collection):
    return required_collection in data.collections
```

**Verify GREEN**
```bash
$ python -m pytest tests/blender/test_export_validation.py -v
PASS
```

## Verification Checklist

- [ ] Every new scene/script behavior has a validation
- [ ] Observed each validation fail before implementing
- [ ] Wrote minimal change to pass validation
- [ ] Relevant validation suite passes
- [ ] Output is clean and reproducible
- [ ] Edge cases and failure modes covered

## Validation Anti-Patterns

When adding utilities, read `@testing-anti-patterns.md` to avoid:
- Validating mock placeholders instead of real scene behavior
- Injecting validation-only hacks into production assets
- Creating brittle checks tied to transient internals

## Final Rule

```
Production scene/script change → validation exists and failed first
Otherwise → not validation-first development
```

## Acceptance Criteria

- For each behavior change, validation was written and observed failing before implementation
- Implementation stayed minimal and tied to validation intent
- Refactor steps preserved green validation status throughout
- Final report contains explicit RED and GREEN evidence

## Relationship to tdd-orchestrator skill

This skill enforces validation-first discipline for individual Blender changes. For pipeline-level orchestration across plan phases, see `tdd-orchestrator`.
