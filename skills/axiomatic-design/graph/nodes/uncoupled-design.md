---
id: uncoupled-design
type: concept
title: Uncoupled design
summary: A diagonal design matrix marks an uncoupled design. Each FR changes with one DP, so the designer can set the DPs in any order.
sources: suh-ch10 s12 s15 s22 s60 s73
skills: axiomatic-decompose axiomatic-review
---

Slide 12 gives the matrix of an uncoupled design as equation (1.4):

```
        | A11  0   0  |
[A] =   |  0  A22  0  |
        |  0   0  A33 |
```

One DP meets each FR, and no DP changes a second FR. Slide 22 shows the change equations:

```
ΔDP1 = ΔFR1 / A11
ΔDP2 = ΔFR2 / A22
ΔDP3 = ΔFR3 / A33
```

Each line holds one FR and one DP. A designer can change any FR through its own DP. The designer can work in any order, and no other FR moves.

An uncoupled design obeys the [Independence Axiom](independence-axiom.md) without a condition. A [decoupled design](decoupled-design.md) obeys it only when the DPs follow the right order. The slide formulas show that the decoupled design leaves less room for change. Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

The deck gives the sum for [information content](information-content.md) in this case. For n FRs, add the value for each FR (slide 73).

The top level of the [refrigerator](ex-refrigerator.md) gives the deck's example (slide 60). The freezer section meets FR1, freeze food. The chiller section meets FR2, keep food cold:

|     | DP1 | DP2 |
|-----|-----|-----|
| FR1 | X   | 0   |
| FR2 | 0   | X   |

## Links

- satisfies: [Independence Axiom](independence-axiom.md)
- judged-by: [design matrix](design-matrix.md)
- contrasts-with: [decoupled design](decoupled-design.md), [coupled design](coupled-design.md)
