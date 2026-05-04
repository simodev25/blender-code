# Root Cause Tracing

Structured techniques to move from Blender symptom to true root cause.

## 1) 5 Whys (Fast Causal Drill-Down)

Use when the failure path is short and understandable (single script, single stack, single object chain).

Process:
1. State the observed symptom clearly.
2. Ask “Why did this happen?” and answer with evidence.
3. Repeat up to five times (or until cause becomes actionable).
4. Validate the final cause by reproducing and proving the chain in Blender context.

Rule: if an answer is speculative, pause and collect evidence first.

## 2) Fault Tree Analysis (Complex Systems)

Use when multiple causes could trigger the same Blender failure (e.g., black render, broken rig, failed export).

Process:
1. Put the top failure at the root.
2. Branch into possible contributing events.
3. Mark each branch with AND/OR relationship.
4. Test branches to eliminate impossible paths (settings, dependencies, data corruption, script logic).
5. Isolate the minimal failing combination.

Tip: start broad, then prune aggressively with console logs, dependency checks, and frame-based diagnostics.

## 3) Causal Chain Mapping (Timeline-Based)

Use when sequence and timing matter (depsgraph updates, frame handlers, simulation cache, driver evaluation).

Process:
1. Build a timestamped event timeline.
2. Map data transformations across Blender boundaries (scene data → depsgraph → viewport/render/export).
3. Highlight first point where expected state diverges.
4. Confirm the upstream trigger for that divergence.
5. Define the corrective action at the earliest reliable point.

## When to Stop Digging

Stop when all conditions are true:
- You can reproduce the issue deterministically (or bounded conditions).
- You identified the earliest actionable cause, not just a downstream symptom.
- One targeted fix explains and resolves the observed behavior.
- A validation/render/export step proves regression protection.

If further digging does not change the fix strategy, move to implementation.
