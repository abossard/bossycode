---
name: axiomatic-review
description: Review an existing design, architecture, diff or codebase for coupling between requirements with Axiomatic Design. Recover the FRs and DPs, fill a design matrix from evidence, classify it, and propose the smallest change that restores independence. Use when a fix for one requirement keeps breaking another, when one setting tunes several behaviours, when modules or teams must change in lockstep, when tuning never settles, or when the user asks for a coupling, independence or axiomatic design review.
---

# Axiomatic review

Accept a question, a design document, a subsystem or a diff. Treat implementation and tests as read-only, and save only the review artifacts that were asked for.

The review answers one question: can each requirement be met and changed without disturbing the others? The answer is a design matrix in which every mark has evidence, and that matrix is the finding.

Read [the one-page core](../../axiomatic/CORE.md) first, unless it is already in this conversation. Paths are relative to this file. The shell starts in the user's project, so resolve a path before running it. `adx` below stands for `python3 ../../axiomatic/tools/adx.py`.

## Steps

1. **Recover the FRs.** Take them from what must hold: acceptance tests, the public contract, service level objectives, the issue behind the review. Module names describe the solution, so they are no source for FRs. Write each FR as a verb with a range and mark it `stated` with its location, or `inferred`. Keep to the FRs in the complaint and the ones that share parts with them. Done when every FR in scope names where it was found.

2. **Recover the DPs.** For each FR find the thing that people change to make it hold: a module, a function, a schema, a setting. Note every FR that has no DP of its own and every DP that serves no FR. Done when every FR and every DP in scope is accounted for.

3. **Fill in the matrix from evidence.** For each cell ask: when this DP changes, can this FR leave its range? Mark X, 0 or `?`. Label the evidence for each X: `ran` (a test of the FR failed when the DP changed), `read` (the code path of the FR uses the DP, with file and line), or `history` (past changes for the FR touched the DP). A cell that nobody checked is `?`. Done when every X off the diagonal has a citation.

4. **Classify.** Run `adx matrix <file>` on the matrix and report its output.

5. **Check for the known mistakes.**

   | Mistake | Shows as |
   |---------|----------|
   | Too few DPs | Two FRs share one DP. |
   | Decoupled design not recognized | The marks form a triangle, and the order is written nowhere. |
   | More DPs than FRs | A DP with an empty column. |
   | Not robust | The matrix is fine, but an FR is met only on a good day. |
   | Symptom treated, cause left | The same failure returns, and the FR behind it was never stated. |
   | A means inside an FR | A requirement names a technology. |

6. **Propose the smallest repair.** Try them in this order: record the sequence of a decoupled design; remove one mark that the tool names; add or split a DP; replace a DP; question the FRs, which needs the person who owns them. Write the matrix as it would be after the repair and classify it with the tool. Done when the tool reports the repaired matrix as uncoupled or decoupled, or the review says that no such repair was found.

7. **Hand over where another lens fits.** An X that travels through an interface, or a repair that adds a module boundary: `ousterhout-review`. An X that exists because of shared state, effect order, retries or timing: `simplicity-review`. Write the report with `stop-slop`.

## Return

1. The FRs and DPs, each with where it was found.
2. The matrix as found, the tool's output, and the evidence for each X off the diagonal.
3. The mistakes that apply, each tied to cells of the matrix.
4. The proposed repair, the matrix after it, and the tool's output for that matrix.
5. What stays uncertain: every `?`, every inferred FR, and what was not examined.

A decoupled design is acceptable. Report it as such, with its sequence, and propose a restructuring only for a design that is coupled.

## Read when

- How to read an X for software and which evidence counts: [reading a design matrix for software](../../axiomatic/graph/nodes/sw-design-matrix.md).
- Which symptom points to which pattern and repair: [signs of coupling in code](../../axiomatic/graph/nodes/sw-coupling-signals.md).
- A complete review to copy the shape from: [a retry policy](../../axiomatic/examples/review-retry-policy.md).
- How this lens fits with the other two: [related lenses](../../axiomatic/graph/nodes/sw-related-lenses.md).
