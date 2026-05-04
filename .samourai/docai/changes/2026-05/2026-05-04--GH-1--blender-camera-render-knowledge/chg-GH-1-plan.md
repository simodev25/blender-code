---
id: chg-GH-1-blender-camera-render-knowledge
status: Proposed
created: 2026-05-04T15:30:31Z
last_updated: 2026-05-04T15:30:31Z
owners: [engineering]
service: agent-framework
labels: [blender, documentation, agent-guidance, knowledge-base]
links:
  change_spec: ./chg-GH-1-spec.md
summary: >
  Introduce a canonical Blender camera & render reference (defaults + heuristics),
  link it from agent instructions, and add measurable camera/render validation
  criteria to the scene review checklist.
version_impact: minor
---

# IMPLEMENTATION PLAN — GH-1: Blender Camera & Render Knowledge Base for AI Agents

## Context and Goals

This plan implements the documentation-only change specified in `./chg-GH-1-spec.md` by:

- Creating a canonical Blender camera & render reference document with deterministic defaults (F-1…F-7).
- Ensuring agent discoverability by linking the reference from agent instruction files (F-8, NFR-1).
- Adding objective camera & render quality pass/fail criteria to the scene review checklist (F-9, NFR-4).

Open questions (from spec):

- **OQ-1**: Who owns ongoing updates on Blender major releases?
- **OQ-2**: Where should the knowledge document live (system spec vs. knowledge path)? **Decision needed: consult `@architect` if conventions are unclear.**
- **OQ-3**: Preferred format for `focal_factor` table (Markdown vs. YAML vs. code block)?
- **OQ-4**: Should portrait be split into environmental vs close-up entries (50 vs 85) for determinism?

## Scope

### In Scope

- **F-1** Focal length presets per scene type (≥ 5 at launch).
- **F-2** Sensor size defaults and clipping plane defaults (at least: standard, product/macro, architectural exterior).
- **F-3** Camera positioning heuristic: `distance = subject_bounding_box_diagonal × focal_factor`, with tabulated `focal_factor` per scene type.
- **F-4** Render engine selection rules (Cycles vs EEVEE) with a deterministic decision tree.
- **F-5** Sample count tiers per quality tier (preview/draft/production).
- **F-6** Denoiser defaults (OIDN, required for draft/production; passes specified).
- **F-7** Resolution standards (production ≥ 1920×1080; draft ≥ 1280×720; preview render scale guidance).
- **F-8** Update `.opencode/agent/coder.md` and `.opencode/agent/designer.md` to reference the knowledge doc in Blender guidance.
- **F-9** Update `blueprints/scene-review/scene-review-checklist.md` with measurable camera & render validation criteria.

### Out of Scope

- Artistic composition rules (rule of thirds, leading lines, color theory) (**NG-1**).
- Per-project override mechanisms beyond existing `project-profile.md` (**NG-2**).
- Animation-specific camera work (paths, shake, animated focal length) (**NG-3**).
- Any changes to MCP tools / Blender Python / runtime tooling (**NG-4**).
- GPU/hardware-specific optimization guidance (**NG-5**).

### Constraints

- Documentation-only change: Markdown/instruction/checklist updates; no compiled code and no MCP/tooling modifications.
- Maintain “defaults + documented override” pattern (DEC-2) to avoid over-constraining valid non-standard choices.
- Checklist items must be measurable (NFR-4): numeric thresholds or explicit enumerations.

### Risks

- **RSK-1**: Defaults may be treated as hard constraints. Mitigate by explicitly documenting override rules and requiring overrides to be documented in project context.
- **RSK-2**: Defaults may become stale across Blender major releases. Mitigate by version-tagging all tables (Blender 4.x) and adding a “How to update” section plus an explicit ownership decision (OQ-1).
- **RSK-3**: Reference not loaded in short-context sessions. Mitigate by placing the reference link in a prominent Blender guidance section (near top) in both agent files and keeping it ≤ 1 hop (NFR-1).
- **RSK-4**: Checklist criteria too strict. Mitigate with explicit tolerance (±10 mm) and “documented override” escape valve.

### Success Metrics

- Camera positioning errors reduced to 0 recurring errors for documented scene types (KPI).
- 0 occurrences of sample tiers below minimums (KPI; F-5).
- 100% of documented scene types have corresponding checklist criteria (KPI).
- Knowledge doc linked from ≥ 2 agent instruction files (KPI; F-8).
- All defaults tagged for Blender 4.x (KPI; NFR-3).

## Phases

### Phase 1: Create Blender camera & render reference document

**Goal**: Produce a canonical, version-tagged, deterministic reference document covering camera and render defaults for Blender 4.x (F-1…F-7, NFR-3, NFR-5) and ready to be linked by agents.

**Tasks**:

- [x] **1.1** Resolve and document the canonical location for the knowledge document (addresses **OQ-2**). If conventions are unclear: **Decision needed: consult `@architect`**. (Resolved with `@architect`: canonical path `.samourai/docai/knowledge/blender/camera-render-reference.md`)
- [x] **1.2** Create the Blender camera & render reference document at the decided location, including: (Created `.samourai/docai/knowledge/blender/camera-render-reference.md` with F-1..F-7 defaults and deterministic portrait split)
  - Focal length presets per scene type (≥ 5) with rationale (**F-1**, **NFR-2**)
  - Sensor default 36×24 mm and clipping plane defaults (standard, product/macro, architectural exterior) (**F-2**)
  - Camera positioning heuristic formula + per-scene-type `focal_factor` table and elevation defaults (**F-3**; format choice per **OQ-3**)
  - Render engine decision tree (Cycles vs EEVEE) with deterministic rules (**F-4**)
  - Quality tiers table: preview 64, draft 128, production 256–512 (+ adaptive) (**F-5**)
  - Denoiser defaults: OIDN, when required, passes (combined + albedo + normal) (**F-6**, DEC-3)
  - Resolution standards: production ≥ 1920×1080; draft ≥ 1280×720; preview render-scale guidance (**F-7**)
- [x] **1.3** Add maintainability content: version tag “Blender 4.x” on every defaults table and a “How to update for new Blender major versions” section, including the “review trigger” note and ownership decision placeholder for **OQ-1** (**NFR-3**, **NFR-5**, RSK-2). (Added Blender 4.x tagging per defaults section/table + update procedure + OQ-1 ownership placeholder)

**Acceptance Criteria**:

- Must: **AC-F1-1**, **AC-F2-1**, **AC-F3-1**, **AC-F4-1**, **AC-F5-1**, **AC-F6-1**, **AC-F7-1**, **AC-NFR3-1**.
- Criterion: AC-F1-1 — PASSED (knowledge doc includes deterministic focal-length presets for 6 scene types)
- Criterion: AC-F2-1 — PASSED (sensor default 36×24 mm and 3 clipping profiles documented)
- Criterion: AC-F3-1 — PASSED (`camera_distance = subject_bounding_box_diagonal × focal_factor` with per-scene table)
- Criterion: AC-F4-1 — PASSED (deterministic Cycles vs EEVEE decision tree documented)
- Criterion: AC-F5-1 — PASSED (tier minimums preview/draft/production = 64/128/256+ with failure rule)
- Criterion: AC-F6-1 — PASSED (OIDN defaults + required passes + draft/production failure condition)
- Criterion: AC-F7-1 — PASSED (draft/prod minimum resolutions and failure conditions documented)
- Criterion: AC-NFR3-1 — PASSED (defaults tables/sections tagged Blender 4.x)

**Files and modules**:

- Blender camera & render knowledge document (new; location resolved in **1.1**) (new)

**Tests**:

- Manual audit: confirm the document contains all required tables/rules; confirm every table is tagged “Blender 4.x”; confirm sample/resolution tiers match spec thresholds.

**Completion signal**: `docs(GH-1): add Blender camera/render knowledge reference`

---

### Phase 2: Update agent instructions to reference the knowledge document

**Goal**: Ensure agents discover the reference document during Blender tasks with ≤ 1 navigation step (F-8, NFR-1) and that guidance is consistent with the “defaults + override” policy.

**Tasks**:

- [x] **2.1** Update `.opencode/agent/coder.md` to include a prominent Blender guidance section referencing the knowledge document (explicit path/link), instructing use for camera setup and render configuration via Blender MCP operations (**F-8**, **NFR-1**). (Added “Blender camera & render operations (MCP-first)” section with explicit relative link)
- [x] **2.2** Update `.opencode/agent/designer.md` to reference the knowledge document and add Blender scene guidance limited to camera setup + render quality configuration (avoid artistic composition per **NG-1**) (**F-8**). (Added dedicated Blender section with explicit scope guard against artistic guidance)
- [x] **2.3** Validate discoverability: from each agent file, the knowledge doc is reachable in ≤ 1 hop and the link is stable (relative path preferred) (**NFR-1**, RSK-3). (Both files link directly to `../../.samourai/docai/knowledge/blender/camera-render-reference.md`)

**Acceptance Criteria**:

- Must: **AC-F8-1**.
- Criterion: AC-F8-1 — PASSED (`coder.md` and `designer.md` each include Blender guidance sections linking directly to the canonical knowledge doc in one hop)

**Files and modules**:

- `.opencode/agent/coder.md` (updated)
- `.opencode/agent/designer.md` (updated)

**Tests**:

- Manual navigation test: open each agent file and verify the reference link resolves to the knowledge doc and is placed in a Blender-relevant guidance section.

**Completion signal**: `docs(GH-1): link Blender camera/render reference from agent instructions`

---

### Phase 3: Update scene review checklist with camera & render validation criteria

**Goal**: Add a measurable “Camera & Render Quality” section to the scene review checklist that can deterministically pass/fail a Blender scene’s camera and render configuration (F-9, NFR-4).

**Tasks**:

- [x] **3.1** Add a new checklist section “Camera & Render Quality” to `blueprints/scene-review/scene-review-checklist.md` with measurable criteria: (Added dedicated Blender 4.x section with measurable thresholds/tolerances and override gates)
  - Focal length within ±10 mm of scene-type preset (or documented override)
  - Camera distance is consistent with heuristic range per `focal_factor` (or documented override)
  - Clipping planes match scene-type defaults (or documented override)
  - Render engine matches decision tree (Cycles vs EEVEE)
  - Samples meet tier minimums (preview ≥ 64; draft ≥ 128; production ≥ 256)
  - Denoiser enabled for draft/production with required passes (OIDN)
  - Output resolution meets tier minimums (draft ≥ 1280×720; production ≥ 1920×1080)
- [x] **3.2** Cross-link the checklist section to the knowledge document for definitions, tables, and override policy (**F-9**). (Checklist section links directly to `.samourai/docai/knowledge/blender/camera-render-reference.md`)
- [x] **3.3** Verify measurability: ensure 0 subjective/threshold-free criteria in the new section (**NFR-4**). (All new checks use explicit numeric thresholds, enumerated profiles/engines, or required documented overrides)

**Acceptance Criteria**:

- Must: **AC-F9-1**, **AC-F9-2**, **AC-NFR4-1**.
- Criterion: AC-F9-1 — PASSED (checklist now includes explicit Camera & Render Quality section with deterministic pass/fail items)
- Criterion: AC-F9-2 — PASSED (all required camera/render controls covered: focal length, distance heuristic, clipping, engine, samples, denoiser, resolution)
- Criterion: AC-NFR4-1 — PASSED (new section contains no subjective criteria; each item has numeric thresholds or explicit enumerations/override requirements)

**Files and modules**:

- `blueprints/scene-review/scene-review-checklist.md` (updated)

**Tests**:

- Checklist self-test: run through two hypothetical evaluations:
  1) focal length deviation > 10 mm without override → FAIL; 2) production samples < 256 → FAIL.

**Completion signal**: `docs(GH-1): add camera/render criteria to scene review checklist`

---

### Phase 4: Finalize and Release

**Goal**: Ensure the documentation set is internally consistent, aligned to the spec acceptance criteria, and ready for merge.

**Tasks**:

- [x] **4.1** Spec reconciliation: verify the knowledge document, agent links, and checklist cover all capabilities **F-1…F-9** and acceptance criteria **AC-F1-1…AC-F9-2**, plus **AC-NFR3-1** and **AC-NFR4-1**; resolve mismatches. (Reconciled: knowledge doc contains F-1..F-7 + Blender 4.x tags; `coder.md`/`designer.md` one-hop links satisfy F-8; checklist section satisfies F-9 with measurable thresholds)
- [x] **4.2** Version bump per repo conventions for a `minor` docs change (identify the repo’s canonical versioning file/process and apply the appropriate bump). (Completed with no file change: no canonical repo-wide version artifact/process exists for non-tool docs; tool-local versioning convention not applicable to GH-1 scope)
- [x] **4.3** Housekeeping review: ensure the open-question outcomes are either resolved (preferred) or explicitly documented as remaining (especially **OQ-1** ownership) without blocking baseline correctness. (OQ-1 remains explicitly open in knowledge doc as non-blocking for Blender 4.x baseline; follow-up maintainer assignment required before next Blender major update)

**Acceptance Criteria**:

- Must: All acceptance criteria referenced by phases 1–3 are satisfied and no checklist items violate NFR-4.
- Criterion: Phase 4 final gate — PASSED (AC-F1-1..AC-F9-2 and AC-NFR3-1/AC-NFR4-1 validated via prior phase evidence + final reconciliation audit; no subjective criteria introduced in checklist additions)

**Files and modules**:

- Any repo versioning artifact per conventions (updated)
- `./chg-GH-1-spec.md` (read-only verification; no changes required by this plan)

**Tests**:

- Documentation consistency audit: all links resolve; checklist thresholds match knowledge doc tables; Blender 4.x tagging present on all defaults tables.

**Completion signal**: `docs(GH-1): finalize Blender camera/render guidance release`

---

## Test Scenarios

| ID | Scenario | Phases | AC |
|----|----------|--------|----|
| TS-1 | Focal length preset lookup exists for ≥ 5 scene types and is unambiguous | 1 | AC-F1-1 |
| TS-2 | Sensor defaults and 3 clipping configurations are present and version-tagged | 1 | AC-F2-1, AC-NFR3-1 |
| TS-3 | Camera distance heuristic can be applied using a per-scene `focal_factor` value | 1 | AC-F3-1 |
| TS-4 | Engine decision tree yields deterministic Cycles vs EEVEE selection for documented scene types | 1 | AC-F4-1 |
| TS-5 | Quality tier table enforces minimum samples (64/128/256+) | 1, 3 | AC-F5-1 |
| TS-6 | OIDN defaults specify required passes; draft/production require denoise | 1, 3 | AC-F6-1 |
| TS-7 | Resolution standards are explicit and enforced in checklist | 1, 3 | AC-F7-1 |
| TS-8 | Knowledge document is reachable from coder/designer instructions within ≤ 1 hop | 2 | AC-F8-1 |
| TS-9 | Checklist includes measurable camera/render pass/fail criteria including ±10 mm tolerance and override handling | 3 | AC-F9-1, AC-F9-2, AC-NFR4-1 |

## Artifacts and Links

| Artifact | Location | Type |
|----------|----------|------|
| Change specification | ./chg-GH-1-spec.md | Spec |
| Implementation plan | ./chg-GH-1-plan.md | Plan |
| Blender camera & render knowledge document | ../../../../.samourai/docai/knowledge/blender/camera-render-reference.md | Doc (new) |
| Coder agent instructions | ../../../../.opencode/agent/coder.md | Doc (updated) |
| Designer agent instructions | ../../../../.opencode/agent/designer.md | Doc (updated) |
| Scene review checklist | ../../../../blueprints/scene-review/scene-review-checklist.md | Checklist (updated) |

## Plan Revision Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | plan-writer | Initial plan for GH-1 derived from spec v1.0 |

## Execution Log

| Phase | Status | Started | Completed | Commit | Notes |
|-------|--------|---------|-----------|--------|-------|
| Phase 1: Create Blender camera & render reference document | COMPLETED | 2026-05-04 | 2026-05-04 | c130267 | Architect consulted for OQ-2/OQ-3/OQ-4; canonical knowledge doc created and AC pass evidence recorded. |
| Phase 2: Update agent instructions | COMPLETED | 2026-05-04 | 2026-05-04 | 57af0c9 | Agent guidance now links directly to canonical Blender camera/render reference in one hop (`coder.md`, `designer.md`). |
| Phase 3: Update scene review checklist with camera & render validation criteria | COMPLETED | 2026-05-04 | 2026-05-04 | f46dc12 | Added measurable Blender 4.x camera/render quality checks with thresholds for focal length, distance heuristic, clipping, engine, samples, denoiser, and resolution. |
| Phase 4: Finalize and Release | COMPLETED | 2026-05-04 | 2026-05-04 | - | Reconciled F-1..F-9 and all linked ACs; confirmed version-bump N/A per repo conventions for non-tool docs; retained OQ-1 as explicit non-blocking follow-up. |
