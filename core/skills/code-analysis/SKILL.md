---
name: code-analysis
description: Use when analyzing Blender bpy scripts for quality, API usage patterns, dependencies, and optimization opportunities
---

# Blender Script Analysis

## Overview

Perform structured analysis of Blender scripts/add-ons to assess quality, bpy API usage patterns, dependencies, and optimization opportunities. Provide actionable insights without modifying code.

## Objective

Produce a comprehensive Blender script analysis report covering quality metrics, API patterns, dependency mapping, and prioritized improvement recommendations.

## Inputs

- Target: script file path, add-on module, or tools directory to analyze
- Focus area (optional): "performance", "maintainability", "bpy-api", "pipeline reliability"
- Baseline metrics (optional): previous analysis for comparison

## Outputs

- Code quality assessment with metrics
- Pattern and anti-pattern identification in bpy usage
- Dependency map (internal and external)
- Prioritized improvement recommendations

## Steps

1. **Scope definition** — Identify Blender scripts/modules and boundaries
2. **Static analysis** — Measure complexity, coupling, cohesion, duplication
3. **bpy pattern recognition** — Identify good/poor API usage patterns
4. **Dependency mapping** — Internal modules, external add-ons/libraries
5. **Reliability scan** — Fragile context assumptions, unsafe mode/operator usage
6. **Performance review** — Heavy loops, repeated depsgraph eval, unnecessary data duplication
7. **Synthesize findings** — Prioritize by impact and effort
8. **Generate report** — Structured output with actionable recommendations

## Output Format

```markdown
## Blender Script Analysis Report

**Target**: <scope>
**Date**: <ISO date>
**Files analyzed**: N

### Quality Metrics
| Metric | Value | Rating |
|--------|-------|--------|
| Avg complexity | X | ⚠️ Medium |
| Duplication | X% | ✅ Low |
| Validation coverage | X% | ❌ Below threshold |

### Patterns Found
- ✅ <good bpy pattern>: <where and why it works>
- ⚠️ <anti-pattern>: <where and impact>

### Recommendations (prioritized)
1. [HIGH] <recommendation with rationale>
2. [MEDIUM] <recommendation>
```

## Constraints

- Read-only: never modify analyzed code
- Report only actionable findings with concrete locations
- Distinguish between style preferences and genuine quality issues
- Consider project profile when assessing patterns

## Acceptance Criteria

- All files in scope are analyzed
- Findings include file paths and line numbers
- Recommendations are prioritized by impact
- Critical reliability/safety findings are always flagged regardless of focus area
