# Testing Strategy

## Approach

This repository is a documentation and configuration framework for AI-assisted Blender production. There is no compiled source code.

## Test Types

### Documentation Changes
- **Manual verification**: File existence, content completeness, cross-reference integrity
- **Checklist validation**: Required sections present, no broken links, consistent formatting

### Agent Configuration Changes
- **Discovery verification**: Agents can find referenced documents via standard discovery paths
- **Integration verification**: Updated agent instructions correctly reference new documents

### Scene Validation
- **MCP-based verification**: Scene state inspection via Blender MCP tools
- **Render output verification**: Visual review of rendered outputs against acceptance criteria

## Automation

Documentation and configuration tests are manual. Scene validation tests use Blender MCP tools when available.
