---
name: writing-plans
description: Use when you have a Blender scene spec or production requirements for a multi-step task, before touching scene content or scripts
---

# Writing Plans

## Overview

Write comprehensive Blender implementation plans assuming the artist/TD has zero context for the current scene setup. Document everything needed: which scene files/scripts to touch, what to build, what validations to run, what docs to reference, and how to verify output quality. Keep tasks bite-sized. DRY. YAGNI. Validation-first. Frequent commits.

Assume they are a skilled Blender practitioner, but know little about this project's conventions and validation discipline.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** This should be run in a dedicated worktree (created by brainstorming skill).

**Save plans to:** `docs/blender/plans/YYYY-MM-DD-<scene-name>-plan.md`
- (User preferences for plan location override this default)

## Inputs

- Approved scene spec or clear production requirements
- Current project structure and established scene/script patterns
- Constraints on scope, timeline, and validation expectations
- Preferred output path (if overriding default plan location)

## Outputs

- A complete, step-by-step Blender implementation plan with task checklists
- Concrete file-level and scene-level change map (create/modify/validate targets)
- Execution handoff options with next-step guidance

## Output Format

- Markdown plan file with required header and task sections using checkbox steps
- Each task includes exact paths, concrete code/commands, and expected outcomes

## Scope Check

If the spec covers multiple independent scenes/shots, it should have been broken down during brainstorming. If not, suggest separate plans per scene/shot. Each plan should produce independently reviewable outputs.

## File Structure

Before defining tasks, map out which files/scenes will be created or modified and what each is responsible for. This is where decomposition decisions are locked in.

- Design units with clear boundaries (collections/assets/scripts/render presets).
- Prefer smaller, focused scene/script units over monolithic files.
- Elements that change together should live together (asset packs, collection groups, helper scripts).
- Follow existing project patterns; include targeted cleanup only when it directly supports the requested work.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing validation" - step
- "Run it to make sure it fails" - step
- "Implement minimal scene/script change to pass" - step
- "Run validations and confirm pass" - step
- "Commit" - step

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing the Blender scene outcome]

**Production Approach:** [2-3 sentences about scene approach]

**Tooling:** [Blender version, engine, key add-ons/scripts]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py` or `assets/scenes/<name>.blend`
- Modify: `exact/path/to/existing.py` / `assets/scenes/<name>.blend` (collections/objects)
- Validate: `tests/blender/<validation>.py` or render/export checklist item

- [ ] **Step 1: Write the failing validation**

```python
def test_required_scene_behavior():
    assert condition_is_met is True
```

- [ ] **Step 2: Run validation to verify it fails**

Run: `python -m pytest tests/blender/test_scene_validation.py::test_required_scene_behavior -v`
Expected: FAIL with missing expected scene state

- [ ] **Step 3: Apply minimal implementation**

```python
# Minimal Blender scene/script change needed for this validation
```

- [ ] **Step 4: Run validation to verify it passes**

Run: `python -m pytest tests/blender/test_scene_validation.py::test_required_scene_behavior -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write validations for the above" (without actual checks)
- "Similar to Task N" (repeat the code — the engineer may be reading tasks out of order)
- Steps that describe what to do without showing how (code/check blocks required)
- References to types, functions, or methods not defined in any task

## Remember
- Exact file paths always
- Complete code in every step — if a step changes code, show the code
- Exact commands with expected output
- DRY, YAGNI, validation-first, frequent commits

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

**1. Spec coverage:** Skim each requirement in the scene spec. Can you point to a task that implements/validates it?

**2. Placeholder scan:** Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

**3. Naming/contract consistency:** Do object names, collection names, material names, and script interfaces stay consistent across tasks?

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

## Execution Handoff

After saving the plan, offer execution choice:

**"Plan complete and saved to `docs/blender/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Fresh subagent per task + two-stage review

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review

## Acceptance Criteria

- Plan includes all required structural sections and follows the documented task template
- Every requirement from the source spec is mapped to at least one concrete task
- No placeholders remain; code-affecting steps include concrete code and commands
- Execution handoff is explicit, with clear next-step options for implementation
