---
id: design-matrix
type: concept
title: Design matrix
summary: The design matrix [A] records which DP changes which FR. Its X and 0 pattern sorts a design as uncoupled, decoupled or coupled.
sources: suh-ch10 s10-s12 s15 s66 s71
skills: axiomatic-decompose axiomatic-review
---

The design matrix is [A] in the [design equation](design-equation.md) {FRs} = [A]{DPs} (slide 10). It has one row per FR and one column per DP. Element Aij shows how much FRi changes when DPj changes.

To classify a design, check which elements are zero rather than their size. The deck uses X for nonzero and 0 or O for zero (slides 15 and 66).

The pattern gives three forms (slides 12 and 15):

| Pattern | Name | Independence Axiom |
|---------|------|--------------------|
| Diagonal: each FR has one X, on the diagonal | [uncoupled](uncoupled-design.md) | satisfied |
| Triangular: every X lies on the diagonal or on one side of it | [decoupled](decoupled-design.md) | satisfied, when the DPs are set in order |
| "All other design matrices" | [coupled](coupled-design.md) | violated |

Slide 15 shows the three forms for two FRs:

```
Uncoupled      Decoupled      Coupled
| X 0 |        | X 0 |        | X X |
| 0 X |        | X X |        | X X |
```

The initial order of rows and columns does not determine the matrix form. Reorder them to find a triangle that tells you how to set the DPs. Slide 66 shows this for the refrigerator freezer. Refer to [DP sequence](dp-sequence.md) and [the mistake of missing a decoupled design](mistake-unrecognized-decoupled.md).

The matrix can have any rectangular shape. Fewer columns than rows always mean a [coupled design](theorem-1-insufficient-dps.md). More columns than rows mean a [redundant design](redundant-design.md) (slide 71).

Write a matrix at each level of the [FR and DP hierarchy](fr-dp-hierarchy.md). The process matrix [B] has the same form. Multiply the matrices to get the [concurrent engineering matrix](concurrent-engineering-matrix.md).

![The three forms of the design matrix](../../visuals/matrix-forms.svg)

For the software view, refer to [the design matrix in software](sw-design-matrix.md).

## Links

- part-of: [design equation](design-equation.md)
- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
