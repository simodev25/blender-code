---
name: brainstorming
description: "You MUST use this before any creative Blender work - scene ideation, lookdev, layout, lighting, animation, or render setup. Explores artistic intent and production constraints before implementation."
---

# Blender Scene Brainstorming

Turn high-level creative ideas into production-ready Blender scene directions and specs through structured collaboration.

Start by understanding the project context (existing .blend structure, asset libraries, style guides, delivery constraints), then ask questions one at a time. When intent is clear, present the scene design and get explicit approval before planning execution.

## Inputs

- Creative brief, shot request, or scene objective
- Existing production context (assets, collections, reference renders, docs)
- Constraints gathered through clarifying questions (deadline, render budget, engine)
- Stakeholder preferences (style, mood, shot complexity, output format)

## Outputs

- A validated scene direction (style + composition + technical constraints)
- A written Blender scene spec in the agreed location
- Explicit user approval to move from design to implementation planning

## Acceptance Criteria

- Clarifying questions were asked one at a time until artistic and technical scope was clear
- 2-3 scene approaches with trade-offs were presented and one recommendation was made
- Scene design was presented incrementally and user-approved before planning
- Scene spec document was written, self-reviewed, and confirmed before transition

<HARD-GATE>
Do NOT model, shade, rig, animate, or script anything until the scene design is presented and approved. This applies to EVERY Blender request regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every scene goes through this process. A single still frame, product turntable, or short motion loop — all of them. “Simple” scenes fail fastest when composition, lighting, or render settings are assumed instead of defined.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Explore production context** — inspect scene files, docs, and references
2. **Offer visual companion** (if topic will involve visual questions) — this is its own message, not combined with a clarifying question. See the Visual Companion section below.
3. **Ask clarifying questions** — one at a time, understand style/objects/lighting/camera/output constraints
4. **Propose 2-3 scene directions** — with trade-offs and recommendation
5. **Present scene design** — validate section by section (lookdev, layout, lighting, camera, animation)
6. **Write scene spec** — save to `docs/blender/specs/YYYY-MM-DD-<scene-topic>-spec.md` and commit
7. **Spec self-review** — check placeholders, contradictions, ambiguity, feasibility (see below)
8. **User reviews written spec** — ask user to review the spec file before proceeding
9. **Transition to implementation** — invoke writing-plans skill to create a Blender production plan

## Process Flow

```dot
digraph brainstorming {
    "Explore production context" [shape=box];
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 scene directions" [shape=box];
    "Present scene design sections" [shape=box];
    "User approves scene design?" [shape=diamond];
    "Write scene spec" [shape=box];
    "Spec self-review\n(fix inline)" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore production context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 scene directions";
    "Propose 2-3 scene directions" -> "Present scene design sections";
    "Present scene design sections" -> "User approves scene design?";
    "User approves scene design?" -> "Present scene design sections" [label="no, revise"];
    "User approves scene design?" -> "Write scene spec" [label="yes"];
    "Write scene spec" -> "Spec self-review\n(fix inline)";
    "Spec self-review\n(fix inline)" -> "User reviews spec?";
    "User reviews spec?" -> "Write scene spec" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**The terminal state is invoking writing-plans.** Do NOT invoke modeling/animation implementation skills directly after brainstorming. The ONLY next skill is writing-plans.

## The Process

**Understanding the scene brief:**

- Inspect existing blend organization (collections, naming, linked libraries, camera setup)
- Assess scope early: if the request covers multiple independent shots/environments, split into sub-scenes first
- If too broad for one spec, decompose into sequence blocks (e.g., hero still, motion shot, breakdown render)
- Ask one question at a time to refine direction
- Prefer multiple choice questions when possible, but open-ended is fine too
- Only one question per message
- Focus on visual intent + technical constraints: style, asset list, materials, lighting mood, camera language, frame range, render budget

**Exploring scene directions:**

- Propose 2-3 directions (e.g., realistic, stylized, hybrid)
- Explain trade-offs (render cost, readability, animation complexity, reuse)
- Recommend one direction and justify it against constraints

**Presenting the scene design:**

- Once requirements are clear, present the scene design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: scene composition, object breakdown, material/lookdev, lighting setup, camera plan, animation concept, render/export setup
- Be ready to go back and clarify if something doesn't make sense

**Design for production clarity and reuse:**

- Break the scene into reusable units: environment, hero props, FX, cameras, animation actions, lighting rigs
- For each unit, define responsibility, dependencies, and handoff artifacts
- Keep collection hierarchy clear enough that another artist can navigate without reverse engineering
- Prefer modular assets over monolithic scene blocks

**Working in existing Blender projects:**

- Explore current scene conventions first (naming, collection structure, material libraries, render presets)
- If structure issues block delivery (messy hierarchy, duplicate materials, inconsistent scale), include focused cleanup in the design
- Avoid unrelated cleanup not tied to the requested scene outcome

## After the Design

**Documentation:**

- Write the validated scene spec to `docs/blender/specs/YYYY-MM-DD-<scene-topic>-spec.md`
  - (User preferences for spec location override this default)
- Commit the spec document to git

**Spec Self-Review:**
After writing the spec document, look at it with fresh eyes:

1. **Placeholder scan:** Any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
2. **Internal consistency:** Do lighting/camera/material decisions align with the intended mood and style?
3. **Scope check:** Is this deliverable by a single implementation plan, or should it be split by shot/scene?
4. **Ambiguity check:** Could any requirement be interpreted two different ways? If so, pick one and make it explicit.

Fix any issues inline. No need to re-review — just fix and move on.

**User Review Gate:**
After the spec review loop passes, ask the user to review the written spec before proceeding:

> "Blender scene spec written and committed to `<path>`. Please review it and let me know what to adjust before we write the implementation plan."

Wait for the user's response. If they request changes, make them and re-run the spec review loop. Only proceed once the user approves.

**Implementation:**

- Invoke the writing-plans skill to create a detailed Blender implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.

## Key Principles

- **One question at a time** - Don't overwhelm with multiple questions
- **Multiple choice preferred** - Easier to answer than open-ended when possible
- **YAGNI ruthlessly** - Remove unnecessary shots/assets/sim complexity
- **Explore alternatives** - Always propose 2-3 approaches before settling
- **Incremental validation** - Present design, get approval before moving on
- **Be flexible** - Go back and clarify when something doesn't make sense

## Visual Companion

A browser-based companion for showing viewport captures, render previews, lighting comparisons, camera blocking diagrams, and shot options. It is a tool, not a mode.

**Offering the companion:** When upcoming questions are visual (composition, camera, materials, lighting), offer it once for consent:
> "Some scene decisions are easier with visuals. I can share viewport screenshots, render previews, lighting comparisons, and camera framing options in a browser as we go. This feature is still new and can be token-intensive. Want to try it? (Requires opening a local URL)"

**This offer MUST be its own message.** Do not combine it with clarifying questions, context summaries, or any other content. The message should contain ONLY the offer above and nothing else. Wait for the user's response before continuing. If they decline, proceed with text-only brainstorming.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: **would the user understand this better by seeing it than reading it?**

- **Use the browser** for visual content — viewport comparisons, render lookdev boards, camera framing, lighting tests
- **Use the terminal** for text decisions — constraints, timeline, naming, export requirements, trade-offs

A scene question is not always visual. “What mood should this shot convey?” can be text-first; “Which key-light angle reads the form better?” should be visual.

If they agree to the companion, read the detailed guide before proceeding:
`core/skills/brainstorming/visual-companion.md`
