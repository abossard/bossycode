---
id: sw-related-lenses
type: bridge
title: How Axiomatic Design works with the other review skills
summary: The design matrix shows where FRs change together. Information hiding and action order can show how an X appears and how to remove it.
sources: bridge
skills: axiomatic-review axiomatic-design
---

This node gives our reading. It shows how the Axiomatic Design skills pass work to other skills in this repository. Neither source mentions those books.

**Ousterhout: deep modules and information hiding** (`ousterhout-review`).

Axiomatic Design names the requirements that must stay independent and marks where they fail. It does not state how to shape a module. Ousterhout's lens covers that step. A small interface can hide a decision and turn a mark into 0. A caller changes with the interface, not with the code inside.

Three Ousterhout terms map to the matrix.

| Ousterhout | In the matrix |
|------------|---------------|
| Information leakage | An X that a better interface would have hidden. |
| Pass-through method, shallow layer | A [DP that no FR needs](mistake-excess-dps.md). |
| A change that stays local | A column with one mark. |

Pass the case to `ousterhout-review` when an X travels through an interface. Do the same when a fix adds a module boundary.

**Grokking Simplicity: actions, calculations and data** (`simplicity-review`).

Some coupling travels through time instead of a call. Two features can change each other when they write the same mutable state. They can also change with their run order, even when no interface links them.

A calculation cannot couple in this way because its inputs alone set its result. When two FRs use one action, that action is a shared DP. The [DP sequence](dp-sequence.md) sets the action order for a decoupled design.

Pass the case to `simplicity-review` when shared state, effect order, retries, or timing cause an X.

**stop-slop.** Each skill ends with a report for a reader. Use `stop-slop` to edit that report.

Start by stating the FRs ([problem formulation](problem-formulation.md)). Then fill and classify the matrix ([reading a design matrix for software](sw-design-matrix.md)). After that, ask the two lenses how to remove a mark. A lens can improve a module before the review knows which requirements must stay apart.

## Links

- interprets: [design matrix](design-matrix.md), [Independence Axiom](independence-axiom.md), [coupled design](coupled-design.md)
- requires: [signs of coupling in code](sw-coupling-signals.md)
