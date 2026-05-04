---
name: dispatching-parallel-agents
description: Use when facing 2+ independent Blender tasks that can be worked on without shared state or sequential dependencies
---

# Dispatching Parallel Agents

## Overview

You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

When you have multiple unrelated Blender failures (different validation files, different scene subsystems, different bugs), investigating sequentially wastes time. Independent investigations can happen in parallel.

**Core principle:** Dispatch one agent per independent problem domain. Let them work concurrently.

## Inputs

- A set of Blender issues/failures to investigate or fix
- Scope boundaries for each independent domain
- Constraints per domain (files, collections, assets, or behaviors to avoid changing)
- Expected deliverables from each agent run

## Outputs

- Parallel agent task dispatches with isolated scopes
- Per-domain summaries of root cause, changes, and validation/render/export status
- Integrated decision on whether fixes can be merged safely

## Output Format

- Domain-by-domain summary including: scope, root cause, files changed, and verification
- Consolidated integration note indicating conflicts (or no conflicts) and next action

## When to Use

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "One agent per problem domain" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**Use when:**
- 3+ validation files failing with different root causes
- Multiple scene subsystems broken independently (materials, lighting, rig, export)
- Each problem can be understood without context from others
- No shared state between investigations

**Don't use when:**
- Failures are related (fix one might fix others)
- Need to understand full system state
- Agents would interfere with each other

## The Pattern

### 1. Identify Independent Domains

Group failures by what's broken:
- File A validations: Material assignment integrity
- File B validations: Camera path/frame-range correctness
- File C validations: GLTF export contract

Each domain is independent - fixing material slots shouldn't affect export schema checks.

### 2. Create Focused Agent Tasks

Each agent gets:
- **Specific scope:** One validation file or subsystem
- **Clear goal:** Make these validations pass
- **Constraints:** Don't change other code
- **Constraints:** Don't change unrelated scene/asset domains
- **Expected output:** Summary of what you found and fixed

### 3. Dispatch in Parallel

```typescript
// In Claude Code / AI environment
Task("Fix material-integrity validation failures")
Task("Fix camera-timeline validation failures")
Task("Fix gltf-export contract validation failures")
// All three run concurrently
```

### 4. Review and Integrate

When agents return:
- Read each summary
- Verify fixes don't conflict
- Run full test suite
- Integrate all changes

## Agent Prompt Structure

Good agent prompts are:
1. **Focused** - One clear problem domain
2. **Self-contained** - All context needed to understand the problem
3. **Specific about output** - What should the agent return?

```markdown
Fix the 3 failing validations in scripts/scene_integrity_check.py:

1. "hero mesh must have required material slots" - expected MAT_Hero_Body missing
2. "camera path must stay inside shot frame range" - keyframe exceeds shot end
3. "exported nodes must include required metadata" - expects 3 metadata fields but gets 0

These appear to be independent Blender validation issues. Your task:

1. Read the validation script and understand what each check verifies
2. Identify root cause - scene setup issue, script bug, or expectation mismatch?
3. Fix by:
   - Correcting scene/script logic where needed
   - Replacing brittle waits with condition-based checks if async involved
   - Adjusting validation expectations only if requirements changed

Do NOT hide failures with broad exceptions or disabled checks.

Return: Summary of what you found and what you fixed.
```

## Common Mistakes

**❌ Too broad:** "Fix all the tests" - agent gets lost
**✅ Specific:** "Fix scene_integrity_check.py" - focused scope

**❌ No context:** "Fix the race condition" - agent doesn't know where
**✅ Context:** Paste the error messages and test names

**❌ No constraints:** Agent might refactor everything
**✅ Constraints:** "Do NOT change production code" or "Fix tests only"

**❌ Vague output:** "Fix it" - you don't know what changed
**✅ Specific:** "Return summary of root cause and changes"

## When NOT to Use

**Related failures:** Fixing one might fix others - investigate together first
**Need full context:** Understanding requires seeing entire system
**Exploratory debugging:** You don't know what's broken yet
**Shared state:** Agents would interfere (editing same files, using same resources)

## Real Example from Session

**Scenario:** 6 Blender validation failures across 3 files after scene refactor

**Failures:**
- materials-integrity.test.py: 3 failures (slot mapping issues)
- camera-timeline.test.py: 2 failures (range/keyframe issues)
- export-contract.test.py: 1 failure (metadata missing)

**Decision:** Independent domains - materials, camera timeline, and export contract are separate

**Dispatch:**
```
Agent 1 → Fix materials-integrity validations
Agent 2 → Fix camera-timeline validations
Agent 3 → Fix export-contract validations
```

**Results:**
- Agent 1: Corrected material slot assignment logic
- Agent 2: Fixed keyframe clamping by shot frame range
- Agent 3: Restored required export metadata mapping

**Integration:** All fixes independent, no conflicts, full suite green

**Time saved:** 3 problems solved in parallel vs sequentially

## Key Benefits

1. **Parallelization** - Multiple investigations happen simultaneously
2. **Focus** - Each agent has narrow scope, less context to track
3. **Independence** - Agents don't interfere with each other
4. **Speed** - 3 problems solved in time of 1

## Verification

After agents return:
1. **Review each summary** - Understand what changed
2. **Check for conflicts** - Did agents edit same code?
3. **Run full suite** - Verify all fixes work together
4. **Spot check** - Agents can make systematic errors

## Real-World Impact

From debugging session (2025-10-03):
- 6 failures across 3 files
- 3 agents dispatched in parallel
- All investigations completed concurrently
- All fixes integrated successfully
- Zero conflicts between agent changes

## Acceptance Criteria

- Independent domains were explicitly identified before dispatch
- Each agent prompt contained focused scope, constraints, and expected return format
- Parallel execution was only used for tasks without shared-state dependencies
- Returned results were reviewed and integrated with conflict checks and verification
