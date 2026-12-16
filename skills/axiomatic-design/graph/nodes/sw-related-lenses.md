---
id: sw-related-lenses
type: bridge
title: How Axiomatic Design works with the other review skills
summary: The design matrix shows where FRs change together. Information hiding and action order can show how an X appears and how to remove it.
sources: bridge
skills: axiomatic-review axiomatic-design
---

These skills use other methods to help fix problems found with Axiomatic Design. Neither source mentions the books below.

**Ousterhout: deep modules and information hiding** (`ousterhout-review`).

Axiomatic Design identifies which requirements must stay independent and where a change to one changes another. It does not say how to design a module. Ousterhout's method helps with that step. A small interface can hide a decision and turn an X into a 0. Callers use the interface, not the code inside.

Three Ousterhout terms map to the matrix.

| Ousterhout | In the matrix |
|------------|---------------|
| Information leakage | An X that a better interface would have hidden. |
| Pass-through method, shallow layer | A [DP that no FR needs](mistake-excess-dps.md). |
| A change that stays local | A column with one mark. |

Use `ousterhout-review` when an interface exposes a dependency or when a fix adds a module boundary.

**Grokking Simplicity: actions, calculations and data** (`simplicity-review`).

Features can change each other's results without calling each other. This can happen if the two features write the same mutable state or their order changes the result.

A calculation cannot cause this kind of coupling because only its inputs set the result. If two FRs use the same action, they share a DP. The [DP sequence](dp-sequence.md) gives the order of actions for a decoupled design.

Use `simplicity-review` when shared state, effect order, retries, or timing cause an X.

**stop-slop.** Use `stop-slop` to edit the final report from each skill.

First state the FRs ([problem formulation](problem-formulation.md)). Then fill and classify the matrix ([reading a design matrix for software](sw-design-matrix.md)). Use the two methods above to decide how to remove a mark. Either method can improve a module before you know which requirements must stay independent.

## Links

- interprets: [design matrix](design-matrix.md), [Independence Axiom](independence-axiom.md), [coupled design](coupled-design.md)
- requires: [signs of coupling in code](sw-coupling-signals.md)
