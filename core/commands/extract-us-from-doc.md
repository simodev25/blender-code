---
#
description: Extract structured Blender scene briefs from production documents
agent: jira-analysis
subtask: true
---

<purpose>
Extract structured Blender scene briefs from unstructured documents (creative briefs, storyboard notes, production specs, meeting notes).

User invocation: `/extract-us-from-doc <file_path_or_pasted_content>`

Transforms prose requirements into scene-brief requirements with acceptance criteria, traceability to source sections, and flagged ambiguities.
</purpose>

<inputs>
<arguments>$ARGUMENTS</arguments>
<parsing>
- First argument: file path to document or indicator to use pasted content from conversation
- `--domain <context>`: optional domain context
- `--backlog <workItemRef_prefix>`: optional backlog to check for duplicates
- If no input found:
  ```
  NEEDS_INPUT: document content required
  Usage: /extract-us-from-doc <file_path>
  Or paste document content in the conversation and run: /extract-us-from-doc
  ```
</parsing>
</inputs>

<process>
1. Parse input from $ARGUMENTS or conversation context
2. Load the `us-from-document` skill
3. Parse document structure (sections, headings, bullet points)
4. Identify explicit and implicit requirements
5. Group related requirements into Blender scene brief sections:
   - objects/assets
   - materials/textures
   - lighting/look-dev
   - camera/shot list
   - animation/timeline
   - render/output/export constraints
6. Define testable acceptance criteria for each section
8. Cross-reference with existing backlog if provided
9. Flag ambiguities and contradictions with specific questions
10. Generate output with traceability to source sections
</process>

<output>
After successful execution:
- Number of scene brief requirements extracted
- Structured Blender brief sections with AC
- Traceability: source section → scene requirement
- Ambiguities and questions list
- Suggested priority for each requirement set
</output>

<constraints>
- Never invent requirements not present in the source
- Mark inferred requirements explicitly
- Preserve original terminology from the source
- Flag contradictions between document sections
</constraints>
