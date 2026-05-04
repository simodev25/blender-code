---
#
description: Execute quality gates, fix any issues found, and create a single high-quality Conventional Commit summarizing all changes made.
agent: fixer
subtask: true
---

<purpose>
Run Blender production quality gates, automatically fix scene/output issues, and create one Conventional Commit for applied fixes.

User invocation: `/check-fix [--fast]`

Complements `/check-blender-output` (report-only) by adding remediation. Delegates to `@fixer`, then `@committer` for final commit.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- `--fast`: run fast Blender checks first (scene validation + sample frame checks), then full gates
- No arguments: run fast checks first when available, else run full Blender checks
</parsing>
</inputs>

<process>
1. Discover generated project skills in `.opencode/skills/project/**/SKILL.md`; select up to 2 relevant to Blender validation/render/export.
2. Read `.samourai/ai/agent/project-profile.md` when present and apply correction strategy:
   - TMA: minimal fix, regression protection, preserve existing behavior
   - Build: preserve feature intent, coverage, and release readiness
   - Guide: fix clarity, accuracy, links, and audience fit
   - Mix: classify the failure and apply the matching mode
3. Determine fast-gate strategy for Blender checks (`validate_scene.py`, quick frame render, export smoke-check).
4. Run full Blender quality gates (scene validation, render validation, export integrity, performance budgets) per project conventions.
5. If failures found: systematically diagnose and fix each scene/output issue.
6. Re-run quality gates to verify fixes.
7. Repeat until all gates pass
8. Delegate to `@committer` to create a single Conventional Commit summarizing all fixes
</process>

<output>
After successful execution:
- All Blender quality gates passing
- Single commit with fixes (if any were needed)
- Summary: `project_skills_applied`, `project_profile_applied`, gates run, issues fixed
</output>

<constraints>
- Fix issues systematically — do not skip or ignore failures
- Minimize fix scope — smallest change that resolves the issue
- Preserve existing behavior — fixes must not introduce regressions
- Always re-verify after fixing
- Delegate commit entirely to `@committer`
</constraints>
