---
change:
  ref: GH-1
  type: docs
  status: Proposed
  slug: blender-camera-render-knowledge
  title: "Blender Camera & Render Knowledge Base for AI Agents"
  owners: [engineering]
  service: agent-framework
  labels: [blender, documentation, agent-guidance, knowledge-base]
  version_impact: minor
  audience: internal
  security_impact: none
  risk_level: low
  dependencies:
    internal: [scene-review-checklist, coder-agent-instructions, designer-agent-instructions]
    external: []
---

# CHANGE SPECIFICATION

> **PURPOSE**: Establish a Blender-specific camera and render knowledge base that AI agents automatically discover and apply, eliminating the recurring errors in camera positioning and render quality configuration that stem from the absence of any domain-specific defaults in the agent framework.

## 1. SUMMARY

AI agents operating on Blender scenes via MCP currently have no access to Blender-specific domain knowledge for camera setup or render configuration. This change introduces a canonical Blender camera & render reference document with deterministic defaults per scene type, integrates it into agent discovery paths, and updates the scene review checklist with measurable camera and render quality validation criteria.

The delivered artifacts are entirely within the agent framework layer (documentation, instructions, checklists) — no Blender Python code or MCP tooling is modified.

## 2. CONTEXT

### 2.1 Current State Snapshot

- The agent framework contains generic instructions in `coder.md` and `designer.md` but no Blender-domain knowledge.
- A `scene-review-checklist.md` exists but contains no camera-specific or render-quality thresholds.
- Agents working with Blender via MCP rely solely on general reasoning, leading to non-deterministic, often incorrect, camera and render settings.
- No per-scene-type presets, sensor defaults, or engine-selection heuristics are documented anywhere in the framework.

### 2.2 Pain Points / Gaps

- **GAP-1**: Agents place cameras without reference to scene type, resulting in wrong focal lengths (e.g., wide-angle on a product shot, telephoto on architecture).
- **GAP-2**: Agents configure render engines and sample counts arbitrarily, producing either unusably noisy previews or excessively slow production renders.
- **GAP-3**: Denoiser settings are never systematically applied, compounding render quality issues.
- **GAP-4**: The scene review checklist provides no quantitative camera or render quality criteria, so review passes even when settings are wrong.
- **GAP-5**: No versioning policy exists for Blender-specific defaults, so settings silently become stale as Blender evolves.

## 3. PROBLEM STATEMENT

Because no Blender-specific camera and render domain knowledge is present in the agent framework, AI agents cannot make correct, consistent decisions about camera positioning, focal length selection, or render configuration, resulting in scenes that require repeated manual correction and review cycles that slow delivery and undermine confidence in agent-generated Blender outputs.

## 4. GOALS

- **G-1**: Create a Blender camera & render reference document with deterministic defaults and best practices, organized by scene type and quality tier.
- **G-2**: Integrate this reference into agent discovery paths so agents automatically apply it without requiring per-session prompting.
- **G-3**: Update the scene review checklist with specific, measurable camera positioning and render quality validation criteria derived from the reference document.

### 4.1 Success Metrics / KPIs

| Metric | Target |
|--------|--------|
| Camera positioning errors in agent-generated scenes | Reduce to 0 recurring errors for documented scene types |
| Render sample count misconfigurations | 0 occurrences of preview renders with < 64 samples or production renders with < 256 samples |
| Scene review checklist camera/render coverage | 100% of documented scene types have a corresponding checklist criterion |
| Reference document discoverability | Linked from ≥ 2 agent instruction files (coder and/or designer) |
| Blender version coverage | Defaults tagged to Blender major version (≥ 4.x at creation) |

### 4.2 Non-Goals

- **NG-1**: Artistic composition rules (rule of thirds, leading lines, color theory) — out of scope for this change.
- **NG-2**: Per-project overrides — handled via the existing `project-profile.md` mechanism.
- **NG-3**: Animation-specific camera work (follow paths, camera shake, animated focal length).
- **NG-4**: Modification of MCP tools, Blender Python scripts, or any runtime tooling.
- **NG-5**: GPU/hardware-specific render optimization guidelines.

## 5. FUNCTIONAL CAPABILITIES

| ID | Capability | Rationale |
|----|------------|-----------|
| F-1 | Focal length presets per scene type | Agents need a single authoritative lookup table to select the correct focal length without guessing |
| F-2 | Sensor size and clipping plane defaults | Incorrect sensor size causes field-of-view distortions; clipping plane errors cause geometry disappearance |
| F-3 | Camera positioning heuristics | A formula (e.g., distance = subject_size × focal_factor) gives agents a deterministic starting position |
| F-4 | Render engine selection rules | Agents must choose between Cycles and EEVEE based on scene requirements — no documented rule exists today |
| F-5 | Sample count table per quality tier | Agents need a tiered table (preview / draft / production) to configure samples appropriately |
| F-6 | Denoiser configuration defaults | OpenImageDenoise is the recommended denoiser; agents have no guidance on when and how to enable it |
| F-7 | Resolution standards | A minimum resolution standard (≥ 1920×1080 for production) prevents low-resolution accidental outputs |
| F-8 | Agent instruction linkage | Agent files must reference the knowledge document so it enters the agent's context automatically |
| F-9 | Scene review checklist camera & render criteria | The checklist must include quantitative thresholds so reviews can pass/fail on objective criteria |

### 5.1 Capability Details

**F-1 — Focal length presets per scene type**
A lookup table covering at minimum: product visualization (85 mm), architectural visualization (24 mm), portrait/character (50–85 mm), environment/landscape (24–35 mm), macro/close-up (100 mm+). Each entry includes a rationale note. Agents use the dominant scene type declared in the project profile or inferred from scene content to select the appropriate preset.

**F-2 — Sensor size and clipping plane defaults**
Default sensor: 36 × 24 mm (full-frame equivalent, matching Blender's default camera). Clipping plane defaults: near = 0.1 m, far = 1000 m for standard scenes; near = 0.001 m, far = 10 m for product/macro; near = 1 m, far = 10 000 m for architectural exterior. Agents apply these defaults before any scene-specific override.

**F-3 — Camera positioning heuristics**
A positioning formula expressed as: `camera_distance = subject_bounding_box_diagonal × focal_factor`, where `focal_factor` values are tabulated per scene type alongside the focal length presets. Elevation angle defaults: product (15–30° above horizon), architecture (eye-level ± 10°), portrait (eye-level). Agents use these as a starting position, not a final lock.

**F-4 — Render engine selection rules**
Decision tree: if scene requires accurate global illumination, caustics, or subsurface scattering → Cycles; if scene is real-time preview, stylized, or deadline-critical with acceptable visual fidelity → EEVEE. Each branch lists minimum required settings for that engine.

**F-5 — Sample count table per quality tier**
Three tiers: **preview** (64 samples, Cycles; EEVEE one-frame), **draft** (128 samples, Cycles; EEVEE with ambient occlusion), **production** (256–512 samples, Cycles with adaptive sampling; EEVEE with full post-processing). Agents must not render to production output using preview settings.

**F-6 — Denoiser configuration defaults**
Recommended denoiser: OpenImageDenoise (OIDN). Enable when sample count < 512 in Cycles. Denoise pass: combined + albedo + normal. Agents must explicitly enable the denoiser rather than leaving it in its default off state for draft and production renders.

**F-7 — Resolution standards**
Minimum for production output: 1920×1080 (16:9). Minimum for draft: 1280×720. Preview renders may use 50% render scale. Agents must verify resolution before triggering any render.

**F-8 — Agent instruction linkage**
`coder.md` and `designer.md` must each include a reference to the camera & render knowledge document in their Blender-specific guidance section. The reference must be explicit enough that the document enters the agent's context during any Blender scene task.

**F-9 — Scene review checklist camera & render criteria**
New checklist section with pass/fail criteria: focal length within ±10 mm of scene-type preset (or documented override), camera distance within reasonable range per heuristic, clipping planes set to scene-type defaults, render engine matches scene requirements, sample count meets quality-tier minimum, denoiser enabled for draft and production, output resolution ≥ minimum standard for the declared quality tier.

## 6. USER & SYSTEM FLOWS

```
Flow 1 — Agent setting up a camera for a new Blender scene
  Agent receives task: "set up camera for product render"
  → Agent reads coder.md / designer.md
  → Agent discovers reference link → loads Blender camera & render knowledge document
  → Agent identifies scene type: "product visualization"
  → Agent applies F-1 preset: 85 mm focal length
  → Agent applies F-2 defaults: sensor 36×24 mm, clipping near=0.001m, far=10m
  → Agent applies F-3 heuristic: distance = bounding_box_diagonal × focal_factor(product)
  → Agent positions and configures camera
  → Agent selects render engine per F-4 (Cycles for product accuracy)
  → Agent sets F-5 samples per declared quality tier
  → Agent enables F-6 denoiser (OIDN)
  → Agent verifies F-7 resolution ≥ 1920×1080
  → Camera and render configured deterministically

Flow 2 — Reviewer checking a scene
  Reviewer agent loads scene-review-checklist.md
  → Checklist section: Camera & Render Quality (new, per F-9)
  → For each criterion: evaluate against the scene's actual settings
  → If focal length deviates > 10 mm from preset without documented override → FAIL
  → If sample count < tier minimum → FAIL
  → If denoiser off for production → FAIL
  → All criteria pass → review section PASS
```

## 7. SCOPE & BOUNDARIES

### 7.1 In Scope

- Authoring the Blender camera & render knowledge document as a new artifact under the agent framework knowledge base.
- Defining focal length presets for at minimum 5 scene types (product, architecture, portrait, landscape, macro).
- Defining sensor size, clipping plane defaults, and positioning heuristics.
- Defining render engine selection rules, sample count tiers, denoiser defaults, and resolution standards.
- Updating `coder.md` and/or `designer.md` to reference the new document.
- Updating `scene-review-checklist.md` with a new camera & render quality section containing measurable pass/fail criteria.
- Tagging all defaults with the applicable Blender major version (4.x).

### 7.2 Out of Scope

- [OUT] Artistic composition guidance (rule of thirds, color theory, lighting mood).
- [OUT] Per-project customization beyond what `project-profile.md` already supports.
- [OUT] Animation camera work (follow paths, camera shake, keyframed focal length).
- [OUT] Changes to MCP tools, Blender Python add-ons, or runtime tooling.
- [OUT] GPU or hardware-specific render performance tuning.
- [OUT] EEVEE Next / Blender 5.x-specific settings (deferred to future version).

### 7.3 Deferred / Maybe-Later

- Dedicated Blender camera/render skill (agent skill file) — useful for complex session workflows but not required for baseline correctness; consider for a follow-up change.
- Automated validation of Blender scene settings via MCP tooling (would require runtime integration — out of scope for a documentation change).
- Coverage of additional scene types: interior architectural, underwater, aerial.
- Lens distortion and depth-of-field configuration guidelines.

## 8. INTERFACES & INTEGRATION CONTRACTS

### 8.1 REST / HTTP Endpoints

N/A — This change is purely documentation within the agent framework.

### 8.2 Events / Messages

N/A

### 8.3 Data Model Impact

| ID | Element | Description |
|----|---------|-------------|
| DM-1 | Blender camera & render knowledge document | New artifact; structured document with lookup tables, heuristics, and decision rules |
| DM-2 | `scene-review-checklist.md` — Camera & Render section | New section added to existing artifact; extends the checklist schema with pass/fail criteria |
| DM-3 | Agent instruction files (`coder.md`, `designer.md`) | Updated to include a reference/link to DM-1 in the Blender guidance section |

### 8.4 External Integrations

N/A — No external APIs or vendor services are affected.

### 8.5 Backward Compatibility

All changes are additive. Existing agent instructions are extended with new references; no existing guidance is removed or contradicted. The checklist gains a new section; existing criteria are unchanged. Agents that do not encounter a Blender scene task are unaffected.

## 9. NON-FUNCTIONAL REQUIREMENTS (NFRs)

| ID | Requirement | Threshold |
|----|-------------|-----------|
| NFR-1 | Discoverability — reference document must be reachable within 1 hop from any Blender-relevant agent instruction file | ≤ 1 navigation step from `coder.md` or `designer.md` |
| NFR-2 | Completeness — focal length presets must cover at least 5 distinct scene types at launch | ≥ 5 scene types documented |
| NFR-3 | Versioning — all default values must be annotated with the Blender major version they apply to | 100% of default tables carry a version tag |
| NFR-4 | Measurability — every checklist criterion must have a quantitative threshold or explicit enumerated value; no subjective criteria | 0 checklist items without a measurable threshold |
| NFR-5 | Maintainability — document must include a "How to update" section that describes the update process for new Blender major versions | Present and covers version bump procedure |

## 10. TELEMETRY & OBSERVABILITY REQUIREMENTS

N/A — This change introduces documentation artifacts only. No runtime telemetry is applicable. Future tooling changes that automate scene validation (see §7.3 deferred items) would introduce observability requirements at that time.

## 11. RISKS & MITIGATIONS

| ID | Risk | Impact | Probability | Mitigation | Residual Risk |
|----|------|--------|-------------|------------|---------------|
| RSK-1 | Reference document constrains artistic freedom, leading agent to refuse or override valid non-standard camera choices | M | M | Implement as "defaults + documented override" pattern — agents apply defaults unless a project-profile.md or explicit instruction overrides; override must be logged | L |
| RSK-2 | Reference staleness — defaults become incorrect as Blender evolves (e.g., EEVEE Next changes render pipeline significantly) | M | H | Version-tag all defaults; add a "Review trigger" note (review on each Blender major release); create an OQ for maintenance ownership | M |
| RSK-3 | Agent instructions are not actually read by agents in short-context sessions, so linkage (F-8) provides no real benefit | H | L | Reference must be in the opening/preamble section of agent instruction files, not buried; test discoverability manually after integration | L |
| RSK-4 | Checklist criteria are too strict, causing legitimate scenes to fail review unnecessarily | L | M | Include a ±10 mm tolerance on focal length and explicit "with documented override" escape valve in all criteria | L |

## 12. ASSUMPTIONS

- Agent instruction files (`coder.md`, `designer.md`) are read at the start of relevant Blender tasks, making a reference link sufficient for discoverability.
- `project-profile.md` is the accepted mechanism for per-project overrides; this change does not need to create a new override mechanism.
- Blender 4.x is the current target version; defaults are valid for Blender 4.0–4.x.
- The scene review checklist is consulted by a reviewer agent (or human) after scene generation; adding criteria there will be acted upon.
- "Scene type" can be determined from either `project-profile.md` or from agent inference based on scene content — no new metadata schema is required.

## 13. DEPENDENCIES

| Direction | Item | Notes |
|-----------|------|-------|
| Depends on | `scene-review-checklist.md` | Must exist and be editable; new section appended |
| Depends on | `coder.md` | Must exist and have a Blender guidance section or allow one to be added |
| Depends on | `designer.md` | Same as coder.md |
| Blocks | Any future Blender camera/render skill | Skill would reference and extend the knowledge document created here |
| Blocks | Automated scene validation tooling | Would consume the structured defaults from the knowledge document |

## 14. OPEN QUESTIONS

| ID | Question | Context | Status |
|----|----------|---------|--------|
| OQ-1 | Who is the designated owner responsible for updating the reference document on each Blender major release? | RSK-2 requires a maintenance owner; not identified in planning context | Open — decision needed |
| OQ-2 | Should the knowledge document live under `.samourai/docai/spec/` (system spec) or a new `.samourai/docai/knowledge/blender/` path? | Path determines discoverability convention and agent loading behavior | Open — consult `@architect` if conventions are unclear |
| OQ-3 | Is there a preferred format for the focal_factor table (plain Markdown table vs. YAML front matter vs. inline code block)? | Format affects how readily agents can parse and apply the values | Open — team preference |
| OQ-4 | Should portrait scenes distinguish between 50 mm (environmental portrait) and 85 mm (close-up portrait) as separate entries? | Planning context lists "50–85 mm" as a range — a range is harder for agents to apply deterministically | Open — recommend splitting into two sub-types |

## 15. DECISION LOG

| ID | Decision | Rationale | Date |
|----|----------|-----------|------|
| DEC-1 | Change type is `docs`, not `feat` | The deliverable is documentation and instruction updates within the agent framework; no runtime feature is added | 2026-05-04 |
| DEC-2 | Defaults follow "defaults + override" pattern, not hard constraints | Preserves artistic flexibility while providing deterministic starting points for agents | 2026-05-04 |
| DEC-3 | OpenImageDenoise (OIDN) selected as recommended denoiser over OptiX | OIDN is CPU-compatible and hardware-agnostic; OptiX requires NVIDIA GPU — OIDN is safer as a default | 2026-05-04 |
| DEC-4 | Dedicated Blender skill deferred to a follow-up change | Skill infrastructure adds complexity not required for baseline correctness; a document + checklist update is sufficient for the first iteration | 2026-05-04 |

## 16. AFFECTED COMPONENTS (HIGH-LEVEL)

| Component | Impact |
|-----------|--------|
| Blender camera & render knowledge document | New |
| `scene-review-checklist.md` | Updated — new Camera & Render Quality section |
| `coder.md` | Updated — Blender guidance section references new document |
| `designer.md` | Updated — Blender guidance section references new document |

## 17. ACCEPTANCE CRITERIA

| ID | Criterion | Linked |
|----|-----------|--------|
| AC-F1-1 | **Given** an agent is performing a Blender camera setup task, **when** the agent consults the knowledge document, **then** it can retrieve a focal length preset for each of at least 5 documented scene types without ambiguity | F-1 |
| AC-F2-1 | **Given** the knowledge document exists, **when** an agent reads the sensor and clipping defaults, **then** it finds sensor size (36×24 mm) and at least 3 distinct clipping plane configurations (standard, product/macro, architectural exterior) | F-2 |
| AC-F3-1 | **Given** the knowledge document exists, **when** an agent needs to position a camera, **then** it can apply the `distance = subject_bounding_box_diagonal × focal_factor` formula using a tabulated `focal_factor` value for the scene type | F-3 |
| AC-F4-1 | **Given** a scene description, **when** an agent applies the render engine selection rules, **then** it selects Cycles for accuracy-critical scenes and EEVEE for deadline-critical or stylized scenes, with no ambiguous cases for the documented scene types | F-4 |
| AC-F5-1 | **Given** a quality tier is declared (preview / draft / production), **when** an agent configures sample count, **then** it sets samples to ≥ 64 for preview, ≥ 128 for draft, and ≥ 256 for production; setting samples below tier minimum is a validation failure | F-5 |
| AC-F6-1 | **Given** a draft or production render is being configured, **when** the agent applies denoiser defaults, **then** it enables OIDN with combined + albedo + normal passes; denoiser-off for draft or production is a validation failure | F-6 |
| AC-F7-1 | **Given** a production render is being configured, **when** the agent verifies resolution, **then** it confirms resolution ≥ 1920×1080; any production render configured below this threshold is a validation failure | F-7 |
| AC-F8-1 | **Given** an agent loads `coder.md` or `designer.md`, **when** the agent encounters a Blender scene task, **then** the Blender camera & render knowledge document is referenced within the Blender-specific guidance section and reachable in ≤ 1 navigation step | F-8 |
| AC-F9-1 | **Given** the updated `scene-review-checklist.md`, **when** a reviewer agent evaluates a Blender scene, **then** the checklist contains a Camera & Render Quality section with pass/fail criteria covering focal length, clipping planes, render engine, sample count, denoiser, and output resolution | F-9 |
| AC-F9-2 | **Given** a Blender scene with a focal length deviating > 10 mm from the scene-type preset and no documented override, **when** the reviewer applies the checklist, **then** the focal length criterion evaluates to FAIL | F-9 |
| AC-NFR3-1 | **Given** the knowledge document, **when** any default value table is read, **then** every table is annotated with the Blender major version it applies to (e.g., "Blender 4.x") | NFR-3 |
| AC-NFR4-1 | **Given** the updated scene review checklist, **when** all camera & render criteria are reviewed, **then** each criterion contains a specific numeric threshold or explicit enumerated value — zero criteria are subjective or threshold-free | NFR-4 |

## 18. ROLLOUT & CHANGE MANAGEMENT (HIGH-LEVEL)

This change is entirely additive documentation. Rollout sequence:

1. Create the Blender camera & render knowledge document.
2. Update `scene-review-checklist.md` to add the Camera & Render Quality section.
3. Update `coder.md` and `designer.md` to reference the new document.
4. Commit all artifacts together on the same branch and merge via PR.

No feature flags, database migrations, or coordinated deployment windows are required. The change takes effect immediately upon merge for any agent session that loads the updated instruction files.

Communication: Announce to the engineering team that new Blender camera/render defaults are now codified in the agent framework. Recommend agents run a scene with a known camera setup to validate the reference integration works end-to-end.

## 19. DATA MIGRATION / SEEDING (IF APPLICABLE)

N/A — No data stores, databases, or runtime state are affected by this change.

## 20. PRIVACY / COMPLIANCE REVIEW

N/A — The change introduces internal documentation. No personal data, user data, or regulated information is processed, stored, or transmitted.

## 21. SECURITY REVIEW HIGHLIGHTS

N/A — Documentation artifacts within the agent framework carry no security implications. No new permissions, credentials, API keys, or external surface areas are introduced.

## 22. MAINTENANCE & OPERATIONS IMPACT

- **Version drift risk**: Defaults are valid for Blender 4.x. A review must be triggered upon each Blender major release. The knowledge document must include a "How to update" section specifying: (a) which tables to re-validate, (b) how to bump the version tag, (c) who is responsible.
- **Checklist maintenance**: New scene types added to the knowledge document should trigger a corresponding update to the scene review checklist. Both artifacts should be updated together to remain consistent.
- **Agent instruction drift**: If `coder.md` or `designer.md` undergo major rewrites, the Blender reference link must be preserved. A validation checklist item or PR template note can enforce this.

## 23. GLOSSARY

| Term | Definition |
|------|------------|
| Focal length | The distance (in mm) between the lens and the image sensor when the subject is in focus; determines field of view and perspective compression |
| Scene type | A categorical classification of a Blender scene's primary subject (e.g., product, architecture, portrait) used to select appropriate camera and render defaults |
| Quality tier | A named rendering quality level (preview / draft / production) that determines minimum sample counts and post-processing requirements |
| Cycles | Blender's physically-based path-tracing render engine; high accuracy, higher compute cost |
| EEVEE | Blender's real-time rasterization render engine; lower accuracy, significantly faster |
| OIDN | OpenImageDenoise — an open-source, CPU-compatible AI denoiser integrated in Blender |
| Adaptive sampling | A Cycles feature that allocates more samples to noisy regions; enabled for production renders |
| Clipping plane | Near and far distances beyond which geometry is not rendered; incorrect values cause geometry to disappear |
| Focal factor | A dimensionless multiplier used in the positioning heuristic: `distance = subject_bounding_box_diagonal × focal_factor` |
| MCP | Model Context Protocol — the communication layer through which AI agents interact with Blender |

## 24. APPENDICES

### Appendix A — Focal Length Quick Reference (Draft)

| Scene Type | Focal Length | Focal Factor | Notes |
|------------|-------------|-------------|-------|
| Product visualization | 85 mm | 2.5 | Minimizes perspective distortion on small objects |
| Architectural visualization | 24 mm | 3.0 | Wide field captures full building facade |
| Portrait / character (close-up) | 85 mm | 2.0 | Flattering compression, background separation |
| Portrait / character (environmental) | 50 mm | 2.5 | Natural perspective, context visible |
| Environment / landscape | 24–35 mm | 4.0 | Maximizes scene breadth |
| Macro / close-up | 100 mm+ | 1.5 | Long working distance from subject |

*All values applicable to Blender 4.x with default full-frame sensor (36×24 mm).*

### Appendix B — Sample Count Quick Reference (Draft)

| Quality Tier | Cycles Samples | EEVEE Notes | Denoiser |
|-------------|---------------|-------------|---------|
| Preview | 64 | Single frame, no AO | Optional |
| Draft | 128 | AO enabled | Required (OIDN) |
| Production | 256–512 (adaptive) | Full post-processing | Required (OIDN, all passes) |

*All values applicable to Blender 4.x.*

## 25. DOCUMENT HISTORY

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-05-04 | agent/spec-writer | Initial specification |

---

## AUTHORING GUIDELINES

This spec was authored from a planning-session summary for GH-1. All default values in the appendices are derived from the planning context and established Blender community conventions for Blender 4.x. Sections with no applicable content (REST endpoints, events, data migration, privacy, security) are marked N/A per template instructions. Open questions (OQ-1 through OQ-4) capture information gaps that require human resolution before or during implementation. The appendices contain draft tables that will be refined into the final knowledge document during implementation.

## VALIDATION CHECKLIST

- [x] `change.ref` matches provided `workItemRef` (GH-1)
- [x] `owners` has at least one entry (`engineering`)
- [x] `status` is "Proposed"
- [x] All sections present in order (1–25 + guidelines + checklist)
- [x] ID prefixes consistent and unique (F-1–F-9, AC-F*-*, NFR-1–5, RSK-1–4, DEC-1–4, DM-1–3, OQ-1–4)
- [x] Acceptance criteria reference at least one F-/NFR- ID and use Given/When/Then
- [x] NFRs include measurable values (hop count, scene type count, percentage thresholds)
- [x] Risks include Impact & Probability (H/M/L for both)
- [x] No implementation details (no file-level code paths, no step-by-step tasks)
- [x] No content duplicated from linked docs
- [x] Front matter validates per front_matter_rules
