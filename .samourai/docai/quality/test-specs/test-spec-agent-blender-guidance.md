---
id: TEST-SPEC-agent-blender-guidance
status: Current
created: 2026-05-04
last_updated: 2026-05-04
owners: [engineering]
service: agent-framework
labels: [blender, agent-guidance, test-spec]
links:
  related_changes: ["GH-1"]
  feature_spec: ../../spec/features/feature-agent-blender-guidance.md
  change_test_plan: ../../changes/2026-05/2026-05-04--GH-1--blender-camera-render-knowledge/chg-GH-1-test-plan.md
summary: >
  Test strategy and validation criteria for the agent framework's Blender camera
  and render guidance system.
---

# Test Specification: Agent Blender Guidance System

## Scope

This test specification defines the ongoing validation approach for the agent framework's Blender camera and render guidance system (feature introduced in GH-1).

## Test Strategy

The Blender guidance system is a **documentation-layer feature** consisting of:
- Knowledge base documents
- Agent instruction file updates
- Scene review checklist criteria

Validation is performed through **manual verification** of:
1. Documentation completeness and consistency
2. Cross-reference integrity (links, terminology)
3. Measurability of validation criteria

No automated tests are applicable (no runtime code, no APIs, no executable components).

## Critical Test Scenarios

### TS-1: Knowledge Document Discoverability

**Objective**: Verify agents can discover the Blender knowledge document within 1 navigation step from agent instructions.

**Approach**:
1. Open `.opencode/agent/coder.md`
2. Locate Blender guidance section
3. Verify direct link to `.samourai/docai/knowledge/blender/camera-render-reference.md` exists
4. Repeat for `.opencode/agent/designer.md`

**Success Criteria**:
- Both agent files contain explicit reference to knowledge document
- Link is functional (≤1 hop)
- Link target is the same canonical document

**Frequency**: On every change affecting agent instructions or knowledge document location

---

### TS-2: Knowledge Document Completeness

**Objective**: Verify knowledge document contains deterministic, version-tagged defaults for all documented scene types.

**Coverage**:
- ≥5 scene types with focal length presets
- Sensor defaults (36×24mm)
- ≥3 clipping plane profiles
- Camera positioning heuristic formula + focal_factor table
- Render engine decision tree (Cycles vs EEVEE)
- Sample count tiers (preview/draft/production: 64/128/256+)
- Denoiser defaults (OIDN, required passes)
- Resolution standards (production ≥1920×1080, draft ≥1280×720)
- All defaults tagged "Blender 4.x"
- "How to update" maintenance section present

**Approach**: Manual review of knowledge document structure and content

**Success Criteria**: All required elements present and version-tagged

**Frequency**: On every change affecting knowledge document content

---

### TS-3: Scene Review Checklist Measurability

**Objective**: Verify scene review checklist contains objective, measurable camera/render validation criteria.

**Coverage**:
- Focal length criterion with ±10mm tolerance
- Camera distance criterion with focal_factor heuristic reference
- Clipping planes criterion
- Render engine criterion
- Sample count tier minimums
- Denoiser requirement for draft/production
- Resolution tier minimums
- All criteria include numeric thresholds or explicit enumerations
- No subjective criteria without measurable thresholds

**Approach**: Manual review of `blueprints/scene-review/scene-review-checklist.md` Camera & Render Quality section

**Success Criteria**: All criteria are measurable; zero subjective items

**Frequency**: On every change affecting checklist

---

### TS-4: Cross-Reference Integrity

**Objective**: Verify terminology and validation rules are consistent across knowledge doc, agent instructions, and checklist.

**Coverage**:
- No broken links
- Scene type labels consistent (e.g., "product visualization", "architectural exterior")
- Quality tier names consistent (preview/draft/production)
- Validation failure conditions aligned (e.g., denoiser-off fails draft/production in both knowledge doc and checklist)
- No conflicting guidance between knowledge doc and checklist

**Approach**: Manual cross-reference audit

**Success Criteria**: Consistent terminology, no contradictions, all links functional

**Frequency**: On every change affecting any of the three artifact types

---

## Test Scenarios by Scene Type

### Product Visualization Scene

**Setup**:
- Scene type: Product visualization
- Subject: Small consumer product
- Quality tier: Production

**Expected Camera Configuration**:
- Focal length: 85mm (±10mm)
- Distance: bbox_diagonal × 2.5 (±15%)
- Elevation: 15-30° above horizon
- Sensor: 36×24mm
- Clipping: near=0.001m, far=10m

**Expected Render Configuration**:
- Engine: Cycles
- Samples: ≥256
- Denoiser: OIDN, passes: combined + albedo + normal
- Resolution: ≥1920×1080

**Validation**: Manual checklist application against these thresholds

---

### Architectural Exterior Scene

**Setup**:
- Scene type: Architectural exterior
- Subject: Building facade
- Quality tier: Production

**Expected Camera Configuration**:
- Focal length: 24mm (±10mm)
- Distance: bbox_diagonal × 3.0 (±15%)
- Elevation: Eye-level ±10°
- Sensor: 36×24mm
- Clipping: near=1m, far=10000m

**Expected Render Configuration**:
- Engine: Cycles (accuracy-critical for GI)
- Samples: ≥256
- Denoiser: OIDN, passes: combined + albedo + normal
- Resolution: ≥1920×1080

**Validation**: Manual checklist application against these thresholds

---

## Validation Failure Scenarios

### Focal Length Deviation

**Scenario**: Scene has focal length 120mm when scene type (product visualization) preset is 85mm, and no documented override exists.

**Expected Outcome**: Checklist focal length criterion evaluates to **FAIL** (deviation >10mm)

---

### Below-Tier Sample Count

**Scenario**: Production render configured with 128 samples (below 256 minimum).

**Expected Outcome**: Checklist sample count criterion evaluates to **FAIL**

---

### Missing Denoiser

**Scenario**: Draft render configured without OIDN denoiser enabled.

**Expected Outcome**: Checklist denoiser criterion evaluates to **FAIL**

---

### Below-Tier Resolution

**Scenario**: Production render configured at 1280×720 (below 1920×1080 minimum).

**Expected Outcome**: Checklist resolution criterion evaluates to **FAIL**

---

## Regression Prevention

### Documentation Drift

**Risk**: Agent instructions or checklist updated without reflecting changes in knowledge document.

**Mitigation**: Run TS-4 (cross-reference integrity) after any documentation change.

---

### Ambiguity Introduction

**Risk**: Scene type defaults regress from deterministic values to ambiguous ranges (e.g., "24-35mm" with no selection rule).

**Mitigation**: TS-2 explicitly checks for determinism; fail if ambiguity detected.

---

## Maintenance Triggers

Re-run all test scenarios when:
- Blender major version changes (e.g., 4.x → 5.x)
- New scene types added to knowledge document
- Checklist validation criteria updated
- Agent instruction files reorganized

## Test Execution Record

| Scenario | Last Run | Result | Notes |
|----------|----------|--------|-------|
| TS-1: Discoverability | 2026-05-04 | PASS | Both coder.md and designer.md link directly to canonical knowledge doc |
| TS-2: Completeness | 2026-05-04 | PASS | 6 scene types, all defaults present and Blender 4.x tagged |
| TS-3: Measurability | 2026-05-04 | PASS | All checklist criteria have numeric thresholds or explicit enumerations |
| TS-4: Integrity | 2026-05-04 | PASS | Consistent terminology and validation rules across all artifacts |

## References

- **Feature Spec**: [feature-agent-blender-guidance.md](../../spec/features/feature-agent-blender-guidance.md)
- **Knowledge Base**: [camera-render-reference.md](../../knowledge/blender/camera-render-reference.md)
- **Change Test Plan**: [chg-GH-1-test-plan.md](../../changes/2026-05/2026-05-04--GH-1--blender-camera-render-knowledge/chg-GH-1-test-plan.md)

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | doc-syncer | Initial test spec derived from GH-1 test plan |
