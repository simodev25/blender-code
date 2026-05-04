# Blender-Code — AI Scene Development Operating System

<p align="center">
  <img src="assets/logo.png" alt="Blender-Code Logo" width="420" />
</p>

---

## 🧭 Quick Navigation

- 📘 User guide: [docs/user-guide.md](docs/user-guide.md)
- 🧱 Blender blueprints: [blueprints/README.md](blueprints/README.md)
- 🔁 Change lifecycle: [core/governance/conventions/change-lifecycle.md](core/governance/conventions/change-lifecycle.md)
- 🏗️ Bootstrap guidance: [core/governance/conventions/onboarding-existing-project.md](core/governance/conventions/onboarding-existing-project.md)

---

## 🎯 Positioning

Blender-Code is an **AI-assisted Blender production environment** that turns a Git repository into a structured scene development operating system.

It combines specialized agents, reproducible workflows, and governance rules so Blender scene production is consistent, reviewable, and scalable.

It uses **Blender MCP as the primary execution layer** — agents inspect, create, modify, validate, render, and export scenes directly via MCP tools. Python/bpy scripting serves as a secondary fallback for operations that MCP cannot cover.

---

## 🚨 Problem Statement

Blender production often suffers from:

- inconsistent scene quality across artists and revisions;
- weak workflow structure from brief to delivery;
- ad-hoc scripting without clear validation;
- fragile or missing direct AI-to-Blender communication paths;
- missing traceability for quality, performance, and review decisions.

Blender-Code addresses this with:

- ✅ standardized scene workflow;
- ✅ specialized Blender agents;
- ✅ MCP-first execution: direct AI-to-Blender communication via MCP tools;
- ✅ validation-first delivery gates;
- ✅ blueprints and governance for repeatable outputs.

---

## 🔁 Standard Workflow

Use this command sequence for tracked Blender changes:

0. `/inspect-blender-scene` (scene state baseline)
1. `/analyze-blender-brief <ref>`
2. `/plan-blender-change <ref>`
3. `/write-blender-spec <ref>` (or `/write-blender-action-spec <ref>` for MCP-first specs)
4. `/write-blender-validation-plan <ref>`
5. `/write-blender-mcp-plan <ref>` (or `/run-blender-plan <ref>`)
6. `/execute-blender-mcp-plan <ref>` (or `/run-blender-plan <ref>`)
7. `/blender-gap-analysis <ref>`
8. `/review-blender-scene <ref>`
9. `/check-blender-output`
10. `/blender-verdict <ref>`
11. `/sync-blender-docs <ref>`
12. `/commit` → `/pr`

---

## 🧩 Blueprints (Blender Production)

Blueprints standardize Blender production artifacts:

- scene workflows
- Blender-specialized agents and skills
- scene review checklists
- scene validation plans
- scene debugging reports
- scene safety policies
- production brief templates

Primary blueprint areas:

- `blueprints/agents/`
- `blueprints/skills/`
- `blueprints/workflows/`
- `blueprints/scene-review/`
- `blueprints/testing/` (validation templates)
- `blueprints/debugging/`
- `blueprints/scene-safety/`
- `blueprints/jira/` (Blender brief templates)
- `blueprints/github/`

---

## 🏗️ Architecture

Blender-Code architecture is layered:

1. **Interaction layer**: commands and agent prompts
2. **Orchestration layer**: PM-driven lifecycle and delegation
3. **Execution layer**: MCP-first scene operations → Python/bpy fallback → CLI validation
4. **Skill layer**: reusable Blender production practices
5. **Context layer**: project profile, change artifacts, local memory
6. **Governance layer**: permissions, evidence, quality gates, PR controls

---

## 🔌 MCP-First Execution Model

Blender-Code uses **Blender MCP** (Model Context Protocol) as the primary interface between AI agents and Blender:

| Priority | Method | Use Case |
|----------|--------|----------|
| 1st | Blender MCP tools | Scene inspection, object CRUD, materials, lights, cameras, rendering, export |
| 2nd | Python/bpy scripts | Complex procedural logic, geometry nodes wiring, custom operators, batch processing |
| 3rd | Blender CLI | Headless rendering, background validation, CI/CD pipelines |

**Execution policy** (applied by all Blender agents):

1. **Inspect via MCP** — query scene state before acting
2. **Plan MCP actions** — determine which MCP tools will achieve the goal
3. **Execute via MCP** — perform scene changes through MCP tools
4. **Verify via MCP** — confirm scene state matches expectations
5. **Python fallback** — use bpy only when MCP cannot fulfill the operation

MCP server: [`blender-mcp`](https://github.com/ahujasid/blender-mcp) — configure in `.opencode/opencode.jsonc` or equivalent adapter config.

---

## ⚙️ Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/FR-PAR-SAMOUR-AI/samourai-devkit/main/scripts/install-remote.sh | bash -s -- --target /path/to/project
```

Local install after clone:

```bash
git clone https://github.com/FR-PAR-SAMOUR-AI/samourai-devkit.git
cd samourai-devkit
./scripts/install-samourai.sh --target /path/to/my-project
```

Useful options:

```bash
./scripts/install-samourai.sh --target /path/to/project --interactive
./scripts/install-samourai.sh --target /path/to/project --dry-run
./scripts/install-samourai.sh --target /path/to/project --force
./scripts/install-samourai.sh --target /path/to/project --editor opencode
./scripts/install-samourai.sh --target /path/to/project --editor vscode --skip-opencode
./scripts/install-samourai.sh --target /path/to/project --editor all
```

---

## ⚡ Quick Start

1. Initialize project context:

```text
/bootstrap
```

2. Start planning a Blender tracked change:

```text
/plan-blender-change GH-123
```

---

## 🧠 What Changes in Practice

**Before**

- Manual Blender work with inconsistent process
- Ad-hoc scripts and undocumented decisions
- Late discovery of scene quality/performance issues

**After**

- Structured brief → spec → plan → implement → validate → review → deliver lifecycle
- Specialized agents for scene architecture, implementation, and review
- Standardized outputs, evidence, and governance checkpoints

---

## 🔐 Governance

Blender-Code enforces:

- explicit agent permissions
- side-effect control for sensitive operations
- validation evidence before completion claims
- commit/PR discipline and traceability

---

## 📘 Getting Started

1. Read: [docs/user-guide.md](docs/user-guide.md)
2. Read: [blueprints/README.md](blueprints/README.md)
3. Read: [core/governance/conventions/change-lifecycle.md](core/governance/conventions/change-lifecycle.md)
4. Install, then run `/bootstrap`
