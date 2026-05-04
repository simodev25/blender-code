---
name: finishing-a-development-branch
description: Use when Blender implementation is complete, validations pass, and you need to decide how to integrate scene work - guides completion with structured options for merge, PR, or cleanup
---

# Finishing a Development Branch

## Overview

Guide completion of Blender production work by presenting clear options and handling the chosen workflow.

**Core principle:** Verify validations → Present options → Execute choice → Clean up.

## Inputs

- Current branch state (branch name, divergence, working tree status)
- Verification evidence (validation command and latest results)
- Base branch target for integration
- User-selected completion option (merge, PR, keep, discard)

## Outputs

- Executed branch-completion workflow aligned with selected option
- Clear status report of branch/worktree outcome
- Any generated merge/push/PR artifacts and cleanup actions

## Output Format

- Final summary stating: selected option, commands executed, resulting branch state, and cleanup state
- If blocked, explicit blocker and required user decision

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## The Process

### Step 1: Verify Validation Gates

**Before presenting options, verify validations pass:**

```bash
# Run project's required Blender validation checks
python -m pytest tests/blender -v
```

**If validations fail:**
```
Validations failing (<N> failures). Must fix before completing:

[Show failures]

Cannot proceed with merge/PR until validations pass.
```

Stop. Don't proceed to Step 2.

**If validations pass:** Continue to Step 2.

### Step 2: Determine Base Branch

```bash
# Try common base branches
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

Or ask: "This branch split from main - is that correct?"

### Step 3: Present Options

Present exactly these 4 options:

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

**Don't add explanation** - keep options concise.

### Step 4: Execute Choice

#### Option 1: Merge Locally

```bash
# Switch to base branch
git checkout <base-branch>

# Pull latest
git pull

# Merge feature branch
git merge <feature-branch>

# Verify validations on merged result
<validation command>

# If tests pass
git branch -d <feature-branch>
```

Then: Cleanup worktree (Step 5)

#### Option 2: Push and Create PR

```bash
# Push branch
git push -u origin <feature-branch>

# Create PR
gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<2-3 bullets of Blender scene/script changes>

## Test Plan
- [ ] <validation steps>
EOF
)"
```

Then: Cleanup worktree (Step 5)

#### Option 3: Keep As-Is

Report: "Keeping branch <name>. Worktree preserved at <path>."

**Don't cleanup worktree.**

#### Option 4: Discard

**Confirm first:**
```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait for exact confirmation.

If confirmed:
```bash
git checkout <base-branch>
git branch -D <feature-branch>
```

Then: Cleanup worktree (Step 5)

### Step 5: Cleanup Worktree

**For Options 1, 2, 4:**

Check if in worktree:
```bash
git worktree list | grep $(git branch --show-current)
```

If yes:
```bash
git worktree remove <worktree-path>
```

**For Option 3:** Keep worktree.

## Quick Reference

| Option | Merge | Push | Keep Worktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. Create PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (force) |

## Common Mistakes

**Skipping test verification**
- **Problem:** Merge broken code, create failing PR
- **Fix:** Always verify validations before offering options

**Open-ended questions**
- **Problem:** "What should I do next?" → ambiguous
- **Fix:** Present exactly 4 structured options

**Automatic worktree cleanup**
- **Problem:** Remove worktree when might need it (Option 2, 3)
- **Fix:** Only cleanup for Options 1 and 4

**No confirmation for discard**
- **Problem:** Accidentally delete work
- **Fix:** Require typed "discard" confirmation

## Red Flags

**Never:**
- Proceed with failing validations
- Merge without verifying validations on result
- Delete work without confirmation
- Force-push without explicit request

**Always:**
- Verify validations before offering options
- Present exactly 4 options
- Get typed confirmation for Option 4
- Clean up worktree for Options 1 & 4 only

## Integration

**Called by:**
- **subagent-driven-development** (Step 7) - After all tasks complete
- **executing-plans** (Step 5) - After all batches complete

**Pairs with:**
- **using-git-worktrees** - Cleans up worktree created by that skill

## Acceptance Criteria

- Tests were verified before options were presented
- Blender validations were verified before options were presented
- Exactly the four documented options were presented to the user
- Only the chosen option was executed, with required confirmation for discard
- Final branch/worktree state was reported clearly and matches executed workflow
