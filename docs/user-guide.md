# Blender-Code User Guide

This guide explains how to install and use Blender-Code as an AI-assisted
operating system for Blender scene development.

## What Blender-Code Is

Blender-Code is a structured production framework installed inside a Git
repository. It gives you:

- specialized AI agents for scene work;
- an MCP-first execution model for direct AI-to-Blender operations;
- command-driven workflows from brief to delivery;
- reusable blueprints for specs, plans, validation, review, and debugging;
- governance and evidence rules so scene changes are traceable.

Blender-Code operates **MCP-first**: agents communicate with Blender primarily through MCP tools, using Python/bpy only as a fallback for operations that MCP cannot handle.

Blender-Code does **not** replace artistic direction, lookdev decisions, or
human review. It improves consistency and delivery discipline.

---

## Installation Model

Blender-Code separates core references, editor adapters, production artifacts,
and temporary traces.

### Core

Installed under `.samourai/core/`:

```text
.samourai/core/governance/
.samourai/core/templates/
.samourai/core/decisions/
```

### Editor adapters

OpenCode adapter:

```text
.opencode/agent/
.opencode/command/
.opencode/skills/
.opencode/opencode.jsonc
```

VS Code/GitHub Copilot adapter:

```text
.github/agents/
.github/prompts/
.github/skills/
.github/copilot-instructions.md
.vscode/settings.json
.vscode/mcp.json
```

### Production artifacts

Generated scene artifacts live under:

```text
.samourai/docai/changes/
.samourai/docai/spec/
.samourai/docai/decisions/
.samourai/docai/planning/
```

Temporary execution traces live under:

```text
.samourai/tmpai/
```

Project profile:

```text
.samourai/ai/agent/project-profile.md
```

---

## Installation

### Prerequisites

- Existing Git repository.
- Blender production context (scene files, pipeline scripts, or asset structure).
- OpenCode or VS Code/GitHub Copilot available.

### Remote installation

```bash
curl -fsSL https://raw.githubusercontent.com/FR-PAR-SAMOUR-AI/samourai-devkit/main/scripts/install-remote.sh | bash -s -- --target /path/to/project
```

### Interactive installation

```bash
./scripts/install-samourai.sh --interactive
```

### OpenCode installation

```bash
./scripts/install-samourai.sh --target /path/to/project --editor opencode
```

### VS Code/GitHub Copilot installation

```bash
./scripts/install-samourai.sh --target /path/to/project --editor vscode --skip-opencode
```

### Core-only installation

```bash
./scripts/install-samourai.sh --target /path/to/project --core-only
```

### Diagnostics / dry-run / force

```bash
./scripts/install-samourai.sh --target /path/to/project --doctor
./scripts/install-samourai.sh --target /path/to/project --dry-run
./scripts/install-samourai.sh --target /path/to/project --force
```

---

## Project Initialization (Blender)

After installation, open the repository and run:

```text
/bootstrap
```

Use `/bootstrap <project-name>` if your repository name is ambiguous.

For Blender projects, bootstrap should capture:

- Blender version(s) and target render engine;
- scene packaging conventions;
- asset libraries and licensing constraints;
- render output expectations;
- validation and review gates.

---

## Standard Blender Workflow

Use these commands in order for tracked scene changes:

```text
/inspect-blender-scene
/analyze-blender-brief <ref>
/plan-blender-change <ref>
/write-blender-spec <ref> OR /write-blender-action-spec <ref> (MCP-first)
/write-blender-validation-plan <ref>
/write-blender-mcp-plan <ref> OR /run-blender-plan <ref>
/execute-blender-mcp-plan <ref> OR /run-blender-plan <ref>
/blender-gap-analysis <ref>
/review-blender-scene <ref>
/check-blender-output
/blender-verdict <ref>
/sync-blender-docs <ref>
/commit
/pr
```

Use MCP-first commands whenever available. Python/bpy scripting is a fallback
when Blender MCP does not cover a required operation.

---

## Blender Agent Roles

| Agent | Responsibility |
|---|---|
| `pm` | Orchestrates the full Blender change lifecycle with MCP-first execution expectations. |
| `coder` | Implements scene changes via MCP tools (Python/bpy fallback). |
| `scene-reviewer` / `reviewer` | Reviews scene outputs and verifies MCP execution evidence against spec and validation plan. |
| `scene-architect` / `architect` | Validates technical structure, performance, pipeline constraints, and MCP-vs-Python execution decisions. |
| `visual-designer` / `designer` | Handles visual quality, composition, and presentation consistency. |
| `test-plan-writer` | Produces Blender validation plans. |
| `runner` | Executes heavy validation/build/render commands and logs evidence. |
| `doc-syncer` | Synchronizes Blender production docs and system docs. |
| `committer` | Creates conventional commits. |
| `pr-manager` | Builds PR description and opening flow. |

---

## MCP-First Execution

Blender-Code uses Blender MCP as the primary execution layer for all scene
operations. This means agents interact with Blender through MCP tools rather
than writing Python scripts.

### What MCP provides

- Scene inspection (objects, materials, lights, cameras, modifiers)
- Object creation, modification, and deletion
- Material and shader assignment
- Lighting and camera control
- Render execution
- Export operations
- Python code execution (as fallback)

### Execution priority

1. **MCP tools** — preferred for all supported operations
2. **Python/bpy** — only when MCP lacks the required capability
3. **Blender CLI** — for headless rendering and CI/CD

### Configuration

Enable Blender MCP in your adapter config (e.g., `.opencode/opencode.jsonc`):

1. Install the Blender MCP addon in Blender
2. Enable the addon and click "Connect"
3. Set `"enabled": true` for the `blender-mcp` server in your config

### Troubleshooting MCP connectivity

- Verify Blender is running with the MCP addon enabled
- Check the addon shows "Connected" status
- Default connection: `localhost:9876`
- If MCP is unavailable, agents fall back to Python/bpy automatically

---

## Example Change

Example: **Create hero environment scene with volumetric lighting**

```text
/inspect-blender-scene
/analyze-blender-brief GH-123
/plan-blender-change GH-123
/write-blender-action-spec GH-123
/write-blender-mcp-plan GH-123
/write-blender-validation-plan GH-123
/execute-blender-mcp-plan GH-123
/review-blender-scene GH-123
/check-blender-output
/blender-verdict GH-123
/sync-blender-docs GH-123
/commit
/pr
```

Expected outputs include:

- Scene spec and validation plan under `.samourai/docai/changes/...`;
- Scene review and validation evidence under `.samourai/tmpai/...`;
- PR description aligned with Blender production deliverables.

---

## Best Practices for Blender-Code

- Start from a clear production brief and acceptance criteria.
- Keep scene changes incremental and evidence-backed.
- Prefer MCP operations over Python scripting.
- Document Python fallback justifications when MCP cannot handle an operation.
- Validate geometry, materials, lighting, and animation explicitly.
- Track asset licensing and external references.
- Prefer reproducible validation steps over ad-hoc checks.
- Keep docs synchronized after accepted scene changes.
- Never treat AI output as final without human artistic and technical review.

---

## Using with OpenCode

Install:

```bash
./scripts/install-samourai.sh --target /path/to/project --editor opencode
```

Launch:

```bash
opencode
```

Typical start:

```text
/bootstrap
@pm deliver blender change GH-123
```

Also verify your OpenCode MCP server configuration before executing scene plans,
then run `/inspect-blender-scene` to confirm connectivity.

---

## Using with VS Code/GitHub Copilot

Install:

```bash
./scripts/install-samourai.sh --target /path/to/project --editor vscode --skip-opencode
```

If subagent delegation is unavailable, run manually:

```text
pm -> spec-writer -> test-plan-writer -> plan-writer -> coder -> runner -> reviewer
```

---

## Troubleshooting

### Invalid OpenCode configuration

```bash
cat .opencode/opencode.jsonc
./scripts/install-samourai.sh --target /path/to/project --editor opencode --force
```

### Missing VS Code agents

Check:

```text
.github/agents/*.agent.md
.github/prompts/*.prompt.md
.github/copilot-instructions.md
```

Restart VS Code and retry.

### Preview installation

```bash
./scripts/install-samourai.sh --target /path/to/project --dry-run
```

### Uninstall

```bash
./scripts/uninstall-samourai.sh --target /path/to/project
```

Use `--dry-run` first, then `--force` when appropriate.

---

## Summary

Recommended path for Blender production:

```text
OpenCode + /bootstrap + Blender command workflow + human scene review
```

For all operational details, also see:

- `README.md`
- `blueprints/README.md`
- `.samourai/core/governance/conventions/change-lifecycle.md`
