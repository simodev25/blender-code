---
id: chg-GH-1-test-plan
status: Proposed
created: 2026-05-04T00:00:00Z
last_updated: 2026-05-04T00:00:00Z
owners: [engineering]
service: agent-framework
labels: [blender, documentation, agent-guidance, knowledge-base]
version_impact: minor
summary: "Add Blender camera/render knowledge doc, link from agent instructions, and extend scene review checklist with measurable criteria."
links:
  change_spec: ./chg-GH-1-spec.md
  implementation_plan: null
  testing_strategy: .samourai/ai/rules/testing-strategy.md
---

# Test Plan - Blender Camera & Render Knowledge Base for AI Agents

## 1. Scope and Objectives

Validate that the new Blender camera & render knowledge base is present, complete, and discoverable by agents via existing instruction files, and that the scene review checklist gains objective, measurable camera/render pass-fail criteria. This plan is scoped to documentation/configuration artifacts only (no Blender runtime tooling changes).

### 1.1 In Scope

- Knowledge document completeness and determinism for documented scene types (focal length presets, focal_factor table, sensor/clipping defaults, positioning heuristic, render engine rules, samples/denoiser/resolution standards).
- Discoverability and cross-reference integrity from agent instruction files (`coder.md`, `designer.md`) to the knowledge document.
- Scene review checklist updates for measurable camera/render criteria, including explicit FAIL condition for focal length tolerance.
- Version-tagging of default tables for Blender 4.x.

### 1.2 Out of Scope & Known Gaps

- Any automated validation via Blender MCP tooling (explicitly deferred/out-of-scope for this docs-only change).
- Visual/artistic composition guidance (non-goal).
- GPU/hardware-specific render optimization guidance (non-goal).
- Verification of actual Blender scene state or rendered outputs.

## 2. References

- Change spec: `./chg-GH-1-spec.md`
- Implementation plan: N/A (no `chg-GH-1-plan.md` in change folder at time of writing)
- Testing strategy: `.samourai/ai/rules/testing-strategy.md`

## 3. Coverage Overview

### 3.1 Functional Coverage (F-#, AC-#)

| AC ID | Description (from spec) | TC ID(s) | Status |
|-------|--------------------------|----------|--------|
| AC-F1-1 | Focal length preset retrievable for ≥ 5 scene types without ambiguity | TC-BLENDERKB-002 | Planned |
| AC-F2-1 | Sensor size + ≥ 3 clipping configurations present | TC-BLENDERKB-002 | Planned |
| AC-F3-1 | Positioning formula + tabulated focal_factor per scene type | TC-BLENDERKB-002 | Planned |
| AC-F4-1 | Render engine selection rules (Cycles vs EEVEE) with no ambiguous cases for documented scene types | TC-BLENDERKB-002 | Planned |
| AC-F5-1 | Sample count tiers enforce ≥64/≥128/≥256 mins; below-min is a validation failure | TC-BLENDERKB-002 | Planned |
| AC-F6-1 | Draft/production: OIDN enabled with required passes; denoiser-off is validation failure | TC-BLENDERKB-002 | Planned |
| AC-F7-1 | Production resolution ≥ 1920×1080; below-min is validation failure | TC-BLENDERKB-002 | Planned |
| AC-F8-1 | `coder.md`/`designer.md` reference knowledge doc; reachable within ≤ 1 navigation step | TC-BLENDERKB-001, TC-BLENDERKB-004 | Planned |
| AC-F9-1 | Checklist contains Camera & Render Quality criteria covering focal length, clipping, engine, samples, denoiser, resolution | TC-BLENDERKB-003 | Planned |
| AC-F9-2 | Checklist focal length criterion fails when >10 mm deviation and no documented override | TC-BLENDERKB-003 | Planned |
| AC-NFR3-1 | Every default value table annotated with Blender major version (e.g., Blender 4.x) | TC-BLENDERKB-002 | Planned |
| AC-NFR4-1 | Every checklist criterion has numeric threshold or explicit enumerated value (no subjective items) | TC-BLENDERKB-003 | Planned |

### 3.2 Interface Coverage (API-#, EVT-#, DM-#)

| Interface ID | Element | TC ID(s) | Notes |
|--------------|---------|----------|-------|
| DM-1 | Blender camera & render knowledge document | TC-BLENDERKB-001, TC-BLENDERKB-002, TC-BLENDERKB-004 | File existence, completeness, and determinism |
| DM-2 | `scene-review-checklist.md` — Camera & Render section | TC-BLENDERKB-003 | Presence + measurability + fail behavior |
| DM-3 | Agent instruction files (`coder.md`, `designer.md`) reference DM-1 | TC-BLENDERKB-001 | Discoverability within ≤1 hop |

### 3.3 Non-Functional Coverage (NFR-#)

| NFR ID | Requirement | TC ID(s) | Status |
|--------|-------------|----------|--------|
| NFR-1 | Discoverability within 1 hop from Blender-relevant agent instruction files | TC-BLENDERKB-001 | Planned |
| NFR-2 | Completeness: ≥ 5 scene types documented at launch | TC-BLENDERKB-002 | Planned |
| NFR-3 | Versioning: 100% of default tables carry Blender major version tag | TC-BLENDERKB-002 | Planned |
| NFR-4 | Measurability: 0 checklist items without thresholds/enumerated values | TC-BLENDERKB-003 | Planned |
| NFR-5 | Maintainability: knowledge doc includes “How to update” section for Blender major versions | TC-BLENDERKB-002 | Planned |

## 4. Test Types and Layers

Per `.samourai/ai/rules/testing-strategy.md`, documentation/configuration changes are verified via **manual verification**:

- **Manual documentation verification**: confirm required artifacts exist; required sections/tables contain values; links/cross-references resolve.
- **Checklist validation**: confirm checklist contains objective, measurable criteria with explicit pass/fail rules.

No unit/integration/contract/E2E tests apply for this docs-only change.

## 5. Test Scenarios

### 5.1 Scenario Index

| TC ID | Title | Type | Impact | Priority | AC Coverage |
|-------|-------|------|--------|----------|------------|
| TC-BLENDERKB-001 | Knowledge doc is discoverable from agent instructions (≤1 hop) | Happy Path | Critical | High | AC-F8-1 |
| TC-BLENDERKB-002 | Knowledge doc is complete, deterministic, and Blender 4.x version-tagged | Happy Path | Critical | High | AC-F1-1, AC-F2-1, AC-F3-1, AC-F4-1, AC-F5-1, AC-F6-1, AC-F7-1, AC-NFR3-1 |
| TC-BLENDERKB-003 | Scene review checklist has measurable Camera & Render Quality criteria (incl. focal length fail rule) | Happy Path | Critical | High | AC-F9-1, AC-F9-2, AC-NFR4-1 |
| TC-BLENDERKB-004 | Cross-reference integrity across updated docs (no broken/ambiguous references) | Regression | Important | Medium | AC-F8-1 |

### 5.2 Scenario Details

#### TC-BLENDERKB-001 - Knowledge doc is discoverable from agent instructions (≤1 hop)

**Scenario Type**: Happy Path
**Impact Level**: Critical
**Priority**: High
**Related IDs**: F-8, AC-F8-1, NFR-1, DM-1, DM-3
**Test Type(s)**: Manual
**Automation Level**: Manual
**Target Layer / Location**: Documentation artifacts (agent instruction files + knowledge document)
**Tags**: @backend @docs

**Preconditions**:

- Repository working tree contains updated agent instruction files referenced by the spec (`coder.md` and `designer.md`).
- The Blender camera & render knowledge document (DM-1) has been created.

**Steps**:

1. Open `coder.md`.
2. Locate the Blender-specific guidance section and find the explicit reference/link to the Blender camera & render knowledge document.
3. Follow the reference in **one navigation step** (e.g., direct link) to the knowledge document.
4. Repeat steps 1–3 for `designer.md`.

**Expected Outcome**:

- Both instruction files reference the knowledge document explicitly.
- The knowledge document is reachable in ≤ 1 navigation step from each instruction file.
- The referenced destination is the same canonical knowledge document (no duplicate/competing sources).

#### TC-BLENDERKB-002 - Knowledge doc is complete, deterministic, and Blender 4.x version-tagged

**Scenario Type**: Happy Path
**Impact Level**: Critical
**Priority**: High
**Related IDs**: F-1, F-2, F-3, F-4, F-5, F-6, F-7, AC-F1-1, AC-F2-1, AC-F3-1, AC-F4-1, AC-F5-1, AC-F6-1, AC-F7-1, NFR-2, NFR-3, NFR-5, AC-NFR3-1, DM-1
**Test Type(s)**: Manual
**Automation Level**: Manual
**Target Layer / Location**: Knowledge document (DM-1)
**Tags**: @docs @render

**Preconditions**:

- The Blender camera & render knowledge document (DM-1) exists and is accessible (e.g., via TC-BLENDERKB-001).

**Steps**:

1. Confirm the document clearly identifies the applicable Blender major version (target is Blender 4.x).
2. Verify the document includes a focal length preset entry for **at least 5 distinct scene types**, including the minimum set from the spec (product, architecture, portrait/character, environment/landscape, macro/close-up).
3. Verify focal length guidance is **deterministic** for each documented scene type:
   - Each scene type has either a single focal length value, or explicitly separated sub-types with clear selection rules (no “pick any value in a range” ambiguity).
4. Verify sensor size default is present and equals **36×24 mm**.
5. Verify clipping plane defaults include **at least 3 distinct configurations** (standard, product/macro, architectural exterior) with explicit near/far values.
6. Verify the camera positioning heuristic is present and matches the formula: `camera_distance = subject_bounding_box_diagonal × focal_factor`.
7. Verify a table exists that provides a `focal_factor` value per scene type (and any sub-types used to remove ambiguity).
8. Verify render engine selection rules are present and explicitly cover:
   - Cycles for accuracy-critical scenes (e.g., GI/caustics/SSS)
   - EEVEE for deadline-critical or stylized scenes
   - No ambiguous outcomes for the documented scene types
9. Verify sample count standards include preview/draft/production tiers with minimums:
   - Preview ≥ 64
   - Draft ≥ 128
   - Production ≥ 256
   and that the document states that below-minimum settings are a **validation failure**.
10. Verify denoiser defaults:
   - Draft and production require **OpenImageDenoise (OIDN)**
   - Required passes: combined + albedo + normal
   - Denoiser-off for draft/production is stated as a **validation failure**
11. Verify resolution standards:
   - Production resolution minimum **≥ 1920×1080**
   - Below-minimum production configuration is stated as a **validation failure**
12. For each default-value table in the knowledge document, verify it is explicitly annotated with the Blender major version it applies to (e.g., “Blender 4.x”).
13. Verify the document includes a **“How to update”** (or equivalent) section that describes how to update defaults for new Blender major versions.

**Expected Outcome**:

- All required defaults, decision rules, and thresholds are present.
- Defaults are deterministic for documented scene types (no ambiguous ranges without explicit disambiguation rules).
- All default-value tables are clearly version-tagged (Blender 4.x).
- The document includes maintainability guidance (“How to update”).

**Notes / Clarifications**:

- If any scene type still uses a range (e.g., “24–35 mm”) without an explicit rule that makes agent choice deterministic, treat as FAIL and track against spec open question OQ-4.

#### TC-BLENDERKB-003 - Scene review checklist has measurable Camera & Render Quality criteria (incl. focal length fail rule)

**Scenario Type**: Happy Path
**Impact Level**: Critical
**Priority**: High
**Related IDs**: F-9, AC-F9-1, AC-F9-2, NFR-4, AC-NFR4-1, DM-2
**Test Type(s)**: Manual
**Automation Level**: Manual
**Target Layer / Location**: Scene review checklist (DM-2)
**Tags**: @docs @checklist

**Preconditions**:

- The repository includes the updated `scene-review-checklist.md` containing the new Camera & Render Quality section.

**Steps**:

1. Open `scene-review-checklist.md`.
2. Locate the Camera & Render Quality section introduced by this change.
3. Verify the section includes pass/fail criteria covering, at minimum:
   - Focal length preset alignment (with tolerance and override rule)
   - Clipping planes (near/far) per scene type defaults
   - Render engine selection (Cycles vs EEVEE) aligned to scene needs
   - Sample count minimums by quality tier
   - Denoiser requirement for draft and production (OIDN) and required passes
   - Output resolution minimums by quality tier (production ≥ 1920×1080)
4. Verify every criterion is measurable:
   - Contains a numeric threshold (e.g., ±10 mm, ≥256 samples) or an explicit enumerated value
   - Contains no subjective language without measurable threshold (e.g., “good”, “reasonable”) unless accompanied by explicit numeric bounds
5. Verify the focal length criterion explicitly defines FAIL behavior:
   - If focal length deviation is **> 10 mm** from scene-type preset and there is **no documented override**, the criterion evaluates to **FAIL**.

**Expected Outcome**:

- Checklist contains a complete Camera & Render Quality section aligned to F-9.
- All criteria are objective and measurable (no threshold-free items).
- Focal length fail condition (>10 mm without override) is explicitly defined.

#### TC-BLENDERKB-004 - Cross-reference integrity across updated docs (no broken/ambiguous references)

**Scenario Type**: Regression
**Impact Level**: Important
**Priority**: Medium
**Related IDs**: F-8, AC-F8-1, NFR-1, DM-1, DM-2, DM-3
**Test Type(s)**: Manual
**Automation Level**: Manual
**Target Layer / Location**: Documentation cross-references among agent instructions, knowledge doc, and checklist
**Tags**: @docs

**Preconditions**:

- `coder.md`, `designer.md`, the knowledge document (DM-1), and `scene-review-checklist.md` have been updated as part of GH-1.

**Steps**:

1. From each referencing document (at minimum `coder.md` and `designer.md`), validate the knowledge-document reference is not stale:
   - Link target exists
   - Link target is readable
2. Confirm there is a single canonical knowledge document (no conflicting duplicates).
3. Verify the knowledge document does not instruct actions that contradict the checklist (e.g., checklist requires denoiser for production but knowledge doc claims it is optional for production).
4. Verify naming and terminology consistency across docs:
   - Scene types use the same labels (e.g., “product visualization”, “architectural visualization”, “macro/close-up”)
   - Quality tiers use the same names (preview/draft/production)

**Expected Outcome**:

- No broken links or ambiguous references.
- Terminology is consistent across instruction files, knowledge doc, and checklist.
- Checklist and knowledge doc are mutually consistent on thresholds and “validation failure” conditions.

## 6. Environments and Test Data

- **Environment**: Local repository working tree (any OS). Use a Markdown viewer/editor that supports link navigation.
- **Test Data**: None required (documentation-only verification).
- **Isolation/Cleanup**: Not applicable.

## 7. Automation Plan and Implementation Mapping

All scenarios for GH-1 are **Manual Only** per repository testing strategy.

| TC ID | Implementation Mapping | Execution | Status |
|-------|------------------------|-----------|--------|
| TC-BLENDERKB-001 | Manual check: `coder.md` / `designer.md` contain explicit reference to DM-1 and it is reachable in ≤1 hop | Open docs; follow link(s) | Manual Only |
| TC-BLENDERKB-002 | Manual check: DM-1 contains required sections/tables/values and Blender 4.x tags, and includes “How to update” | Open DM-1; verify content | Manual Only |
| TC-BLENDERKB-003 | Manual check: `scene-review-checklist.md` contains measurable camera/render criteria and focal length fail rule | Open checklist; verify criteria | Manual Only |
| TC-BLENDERKB-004 | Manual check: no broken links/contradictions across updated docs | Navigate cross-links; compare terminology | Manual Only |

## 8. Risks, Assumptions, and Open Questions

### 8.1 Risks

- **RISK-T1**: Knowledge document location is debated (spec OQ-2), which can cause broken references or inconsistent discovery behavior.
  - Mitigation: Treat discoverability tests (TC-BLENDERKB-001/004) as gating; require a single canonical path and update references accordingly.
- **RISK-T2**: “Deterministic defaults” can regress to ambiguous ranges (e.g., focal length ranges without selection rule), undermining AC-F1-1/AC-F4-1.
  - Mitigation: Enforce determinism check in TC-BLENDERKB-002 and fail if ambiguity remains.

### 8.2 Assumptions

- Agent instruction files are loaded for Blender-related tasks and a direct reference is sufficient for discoverability (spec assumption).
- The scene review checklist is consulted during review and used as an objective pass/fail gate.

### 8.3 Open Questions

- **OQ-1 (from spec)**: Who owns ongoing updates per Blender major release?
- **OQ-2 (from spec)**: Where is the canonical location for the knowledge document (system spec vs knowledge path)?
- **OQ-3 (from spec)**: Preferred format for focal_factor table (Markdown vs YAML vs code block) to optimize agent parsing?
- **OQ-4 (from spec)**: Should portrait and landscape entries be split into deterministic sub-types rather than ranges?

## 9. Plan Revision Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | agent/test-plan-writer | Initial test plan for GH-1 (manual verification for docs/config change) |

## 10. Test Execution Log

| TC ID | Run Date | Result | Notes |
|-------|----------|--------|-------|
