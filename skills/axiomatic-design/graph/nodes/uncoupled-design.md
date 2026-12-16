---
id: uncoupled-design
type: concept
title: Uncoupled design
summary: A diagonal design matrix marks an uncoupled design. Each FR changes with one DP, so the designer can set the DPs in any order.
sources: suh-ch10 s12 s15 s22 s60 s73
skills: axiomatic-decompose axiomatic-review
---

Slide 12 gives the matrix for an uncoupled design in equation (1.4):

```
        | A11  0   0  |
[A] =   |  0  A22  0  |
        |  0   0  A33 |
```

Each FR has one DP. No DP changes a second FR. Slide 22 gives the equations for adjusting the DPs:

```
ΔDP1 = ΔFR1 / A11
ΔDP2 = ΔFR2 / A22
ΔDP3 = ΔFR3 / A33
```

Each equation links one FR to one DP. Adjust any FR through its own DP without changing another FR. The order does not matter.

An uncoupled design obeys the [Independence Axiom](independence-axiom.md) in any order. A [decoupled design](decoupled-design.md) obeys it only if you set the DPs in the correct order. The formulas show that a decoupled design leaves less room for change. Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

For n FRs, add the [information content](information-content.md) of each FR (slide 73).

Slide 60 shows the top level of the [refrigerator](ex-refrigerator.md). The freezer section meets FR1, freeze food. The chiller section meets FR2, keep food cold:

|     | DP1 | DP2 |
|-----|-----|-----|
| FR1 | X   | 0   |
| FR2 | 0   | X   |

## Links

- satisfies: [Independence Axiom](independence-axiom.md)
- judged-by: [design matrix](design-matrix.md)
- contrasts-with: [decoupled design](decoupled-design.md), [coupled design](coupled-design.md)
