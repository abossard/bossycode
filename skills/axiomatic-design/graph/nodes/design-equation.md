---
id: design-equation
type: equation
title: Design equation
summary: The design equation states {FR} = [A]{DP}. The FR vector equals the design matrix times the DP vector. Element Aij shows the FRi change from a DPj change.
sources: suh-ch10 s10 s11 s13; homay-2026 p4
skills: axiomatic-decompose
---

Slide 10 writes the relationship between the [functional requirements](functional-requirement.md) and the [design parameters](design-parameter.md) as an equation:

```
{FRs} = [A] {DPs}
```

The equation also takes a differential form:

```
{dFRs} = [A] {dDPs}
```

[A] is the [design matrix](design-matrix.md). Its elements are partial derivatives:

```
Aij = ∂FRi / ∂DPj
```

Slide 11 writes the matrix and equation for three FRs and three DPs:

```
        | A11 A12 A13 |
[A] =   | A21 A22 A23 |
        | A31 A32 A33 |

FR1 = A11 DP1 + A12 DP2 + A13 DP3
FR2 = A21 DP1 + A22 DP2 + A23 DP3
FR3 = A31 DP1 + A32 DP2 + A33 DP3
```

Read a row to find each DP that changes one FR. Read a column to find each FR that one DP changes. A zero at Aij means that DPj does not change FRi. The zero and nonzero pattern sorts the design into [uncoupled](uncoupled-design.md), [decoupled](decoupled-design.md) or [coupled](coupled-design.md).

The paper asks the designer to write this equation at each level of [zigzagging](zigzagging.md), "to ensure the Independence Axiom is satisfied" (page 4).

The map from DPs to process variables uses the same form. It is the [process design equation](process-design-equation.md) (slide 13).

**Deck erratum.** Slide 10 prints `Aij = ∂FRi/∂DPi`. The second index must be j, as the equations of slide 11 show.

## Links

- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
- refines: [mapping](mapping.md)
- contrasts-with: [process design equation](process-design-equation.md)
