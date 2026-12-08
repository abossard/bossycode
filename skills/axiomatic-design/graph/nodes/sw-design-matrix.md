---
id: sw-design-matrix
type: bridge
title: Reading a design matrix for software
summary: At (FR, DP), an X means that a DP change can move the FR outside its design range. Support each X with code, test, or history evidence.
sources: bridge
skills: axiomatic-decompose axiomatic-review
---

This node gives our reading. The deck states that each element in the [design matrix](design-matrix.md) shows the FR change from a DP change. Software has no partial derivative to measure, so a mark raises a question about change.

**An X at (FRi, DPj) means that a DPj change can move FRi outside its [design range](design-range.md).** Check FRi again after the change. A 0 means that a DPj change cannot move the FR.

A mark is a claim, so write down its evidence. From strongest to weakest:

| Evidence | What was done |
|----------|---------------|
| `ran` | A test of the FR failed when the DP was changed or removed. |
| `read` | The code path that serves the FR calls or reads the DP. Cite the file and line. |
| `history` | Changes for the FR have touched the DP in past commits. |
| `guess` | Nobody checked. Mark it `?` in the matrix. |

An import alone does not make an X. If an interface hides DP decisions, a change inside the DP cannot move caller FRs. The cell then holds 0. This rule links to [information hiding](sw-related-lenses.md).

What the three forms mean for the work:

- [Uncoupled](uncoupled-design.md). One owner handles each requirement. A change request touches one DP, and the other FRs need no new check.
- [Decoupled](decoupled-design.md). An order applies. Build, tune, and migrate in the [DP sequence](dp-sequence.md). Check every lower FR again after an early DP change. A last-DP change stays local.
- [Coupled](coupled-design.md). A fix to one requirement changes another, and a fix to that requirement changes the first. Teams see endless tuning or two bugs that take turns.

The mark shape also gives a clue before classification. A full row means that every DP can change one FR. The row can mark a [constraint](sw-constraints.md). It can also mean that the FR has more than one function, which the graph calls "[holds several FRs](compound-fr.md)". A full column marks a DP that every FR uses, for example a shared configuration object or base class.

`python3 ../../tools/adx.py matrix <file>` classifies a matrix in a Markdown table. It gives the sequence. For a coupled design, it names the smallest mark set to remove.

## Links

- interprets: [design matrix](design-matrix.md), [design equation](design-equation.md), [Independence Axiom](independence-axiom.md)
- requires: [the four domains in software](sw-domains.md)
- leads-to: [signs of coupling in code](sw-coupling-signals.md)
