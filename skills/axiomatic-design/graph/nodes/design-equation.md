---
id: design-equation
type: equation
title: Design equation
summary: The design equation states {FR} = [A]{DP}. The FR vector equals the design matrix times the DP vector. Element Aij shows the FRi change from a DPj change.
sources: suh-ch10 s10 s11 s13; homay-2026 p4
skills: axiomatic-decompose
---

Slide 10 relates [functional requirements](functional-requirement.md) to [design parameters](design-parameter.md):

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

Read a row to see which DPs affect one FR. Read a column to see which FRs one DP affects. If Aij is zero, DPj does not affect FRi. Use the pattern of zero and nonzero entries to classify the design as [uncoupled](uncoupled-design.md), [decoupled](decoupled-design.md) or [coupled](coupled-design.md).

The paper tells designers to write the equation at each level when [zigzagging](zigzagging.md) "to ensure the Independence Axiom is satisfied" (page 4).

The [process design equation](process-design-equation.md) uses the same form to relate DPs to process variables (slide 13).

**Deck erratum.** Slide 10 prints `Aij = ∂FRi/∂DPi`. Use j for the second index, as in the equations on slide 11.

## Links

- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
- refines: [mapping](mapping.md)
- contrasts-with: [process design equation](process-design-equation.md)
