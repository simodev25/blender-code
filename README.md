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

---

## 🚨 Problem Statement

Blender production often suffers from:

- inconsistent scene quality across artists and revisions;
- weak workflow structure from brief to delivery;
- ad-hoc scripting without clear validation;
- missing traceability for quality, performance, and review decisions.

Blender-Code addresses this with:

- ✅ standardized scene workflow;
- ✅ specialized Blender agents;
- ✅ validation-first delivery gates;
- ✅ blueprints and governance for repeatable outputs.

---

## 🔁 Standard Workflow

Use this command sequence for tracked Blender changes:

1. `/analyze-blender-brief <ref>`
2. `/plan-blender-change <ref>`
3. `/write-blender-spec <ref>`
4. `/write-blender-validation-plan <ref>`
5. `/run-blender-plan <ref>`
6. `/blender-gap-analysis <ref>`
7. `/review-blender-scene <ref>`
8. `/check-blender-output`
9. `/blender-verdict <ref>`
10. `/sync-blender-docs <ref>`
11. `/commit` → `/pr`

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
3. **Execution layer**: scene coder/reviewer/architect/designer agents
4. **Skill layer**: reusable Blender production practices
5. **Context layer**: project profile, change artifacts, local memory
6. **Governance layer**: permissions, evidence, quality gates, PR controls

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
