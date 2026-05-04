# Blender Validation Anti-Patterns

Common Blender scene validation pitfalls and how to avoid them.

## 1) Flaky Validations

Symptoms:
- Pass/fail outcomes change without code changes
- Timing, frame cache, or nondeterministic render sensitivity

Avoid by:
- Controlling time and randomness
- Locking seeds/simulation parameters and cache states
- Using deterministic scene fixtures and stable object/material names

## 2) Validation Interdependence

Symptoms:
- Tests pass alone but fail in suite
- Order-dependent behavior

Avoid by:
- Isolating state per test
- Resetting shared scene state between checks
- Avoiding hidden coupling through global Blender context

## 3) Validating Implementation Details Instead of Outputs

Symptoms:
- Checks break after harmless hierarchy cleanup
- Assertions tied to transient internals instead of rendered/exported behavior

Avoid by:
- Asserting observable outcomes (render output, export validity, required scene states)
- Favoring stable contracts over internal object indices/order

## 4) Excessive Faking/Mocking

Symptoms:
- Checks mostly verify synthetic placeholders
- Real Blender integration issues escape validation

Avoid by:
- Faking only expensive/unstable external boundaries
- Keeping core scene/script behavior under real execution
- Using integration validations for critical export/render seams

## 5) Assertion-Free Validations

Symptoms:
- Test executes code but validates nothing
- “No exception thrown” is the only signal

Avoid by:
- Requiring explicit assertions for scene/output behavior
- Verifying object/material/light states, render artifacts, or export report fields

## 6) Slow Validation Loops

Symptoms:
- Feedback loop too long for TDD
- Developers skip local execution

Avoid by:
- Keeping fast scene integrity checks separate from heavy render checks
- Tagging long-running render/export validations
- Parallelizing non-conflicting checks where safe

## Quick Review Checklist

- Deterministic and isolated?
- Output-focused assertions?
- Minimal, justified fakes/mocks?
- At least one explicit assertion?
- Fast enough for frequent local runs?
