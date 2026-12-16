---
id: sw-design-matrix
type: bridge
title: Reading a design matrix for software
summary: At (FR, DP), an X means that a DP change can move the FR outside its design range. Support each X with code, test, or history evidence.
sources: bridge
skills: axiomatic-decompose axiomatic-review
---

In the deck, each cell in the [design matrix](design-matrix.md) shows the effect of a DP on an FR. In code, check what a change can break instead of measuring a partial derivative. This is our reading for software.

**An X at (FRi, DPj) means that changing DPj can put FRi outside its [design range](design-range.md).** Check FRi again after the change. A 0 means that FRi does not change when DPj changes.

Record the evidence for each mark. From strongest to weakest:

| Evidence | What was done |
|----------|---------------|
| `ran` | A test of the FR failed when the DP was changed or removed. |
| `read` | The code path that serves the FR calls or reads the DP. Cite the file and line. |
| `history` | Changes for the FR have touched the DP in past commits. |
| `guess` | Nobody checked. Mark it `?` in the matrix. |

An import alone does not justify an X. If the interface hides the decisions inside the DP, an internal change leaves the caller's FRs unchanged. Mark the cell 0. This is [information hiding](sw-related-lenses.md).

What the three forms mean for the work:

- [Uncoupled](uncoupled-design.md). One owner handles each requirement. Change its DP without checking the other FRs again.
- [Decoupled](decoupled-design.md). Build, tune, and migrate in the [DP sequence](dp-sequence.md). If an early DP changes, check the later FRs again. A change to the last DP stays local to its FR.
- [Coupled](coupled-design.md). A fix to one FR changes another. Fixing the second changes the first. This can lead to more tuning or to two bugs that recur in turn.

A full row shows that every DP can change the same FR. The row can show a [constraint](sw-constraints.md) or a requirement that "[holds several FRs](compound-fr.md)". A full column shows a DP that every FR uses, for example a shared configuration object or base class.

`python3 ../../tools/adx.py matrix <file>` classifies a matrix from a Markdown table. It gives the sequence. For a coupled design, it gives the smallest set of marks to remove.

## Links

- interprets: [design matrix](design-matrix.md), [design equation](design-equation.md), [Independence Axiom](independence-axiom.md)
- requires: [the four domains in software](sw-domains.md)
- leads-to: [signs of coupling in code](sw-coupling-signals.md)
