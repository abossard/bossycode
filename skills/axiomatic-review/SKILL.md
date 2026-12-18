---
name: axiomatic-review
description: Review an existing design, architecture, diff, or codebase for coupling with Axiomatic Design. Recover functional requirements and design parameters, fill a design matrix from evidence, classify it, and recommend the smallest repair that restores independence. Use when one fix breaks another requirement, when one setting tunes multiple behaviors, when modules change together, or when the user asks for a coupling review.
---

# Find what one change can break

| Start with | Finish with |
|------------|-------------|
| A design or change that needs review | Evidence of what changes together and the smallest repair |

This skill needs [axiomatic-design](../axiomatic-design/SKILL.md) in the same parent directory.

Read implementation and test files without changing them. Save only the requested review file.

## Trace the effects

1. **Name the needs.** Use tests, contracts, service levels, and the issue as evidence. Module names do not show what must hold. Record each design range and its source, or mark it `inferred`.
2. **Name what a maintainer changes.** Match each need with the part or setting that meets it. Report the needs and choices that have no match.
3. **Mark the effects.** Put the names in the matrix. Mark `X` if a change can move a need out of range. Label each `X` as `ran`, `read` (file and line), or `history`. Mark unchecked cells with `?`.
4. **Classify the matrix.** Run `python3 ../axiomatic-design/tools/adx.py matrix <file>` from the directory of this file.

## Tell the person what to change

- If the design works in a fixed order, report it. Do not change the structure. Report an unstable need as a robustness issue.
- Otherwise, try the first repair that works:
  1. Record a sequence.
  2. Remove one effect.
  3. Add or split a part.
  4. Replace a part.

Question the needs last. Classify the repaired matrix. Name every unchecked effect, inferred need, and part that you did not examine.

## Follow the cause

Resolve questions yourself when you can.
For a leaky interface, use `ousterhout-review`. For shared state or effect order, use `simplicity-review`.

## Files and examples

Follow the [answer rules](../axiomatic-design/WRITING.md).
Refer to [signs of coupling](../axiomatic-design/graph/nodes/sw-coupling-signals.md) and [the retry example](examples/review-retry-policy.md).
