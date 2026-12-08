---
id: dp-sequence
type: method
title: DP sequence
summary: Set the DPs in the order of a triangular matrix. Start with the FR whose row has one X, then move down the rows.
sources: suh-ch10 s12 s22 s66
skills: axiomatic-decompose axiomatic-review
---

A [decoupled design](decoupled-design.md) keeps its FRs independent only when the designer sets the DPs in a fixed order. The lower triangular matrix on slide 12 gives that order:

```
| FR1 |   | A11  0   0  | | DP1 |
| FR2 | = | A21 A22  0  | | DP2 |
| FR3 |   | A31 A32 A33 | | DP3 |
```

1. Row 1 has one X. Set DP1 to meet FR1.
2. Row 2 has DP1 and DP2. DP1 stays fixed, so set DP2 to meet FR2.
3. Row 3 has all three DPs. DP1 and DP2 stay fixed, so set DP3 to meet FR3.

The formulas on slide 22 use the same order. The line for ΔDP2 uses ΔDP1. The line for ΔDP3 uses ΔDP1 and ΔDP2.

The matrix also shows the cost of a later change. A change to DP1 moves FR2 and FR3, so set DP2 and DP3 again. A change to DP3 moves no other FR.

**Finding the order.** The triangle can stay hidden. A designer can move rows and columns because their written order has no meaning. Slide 66 moves FR12 and DP12 to the first position for the [refrigerator](ex-refrigerator.md) freezer. The matrix then has a lower triangle:

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X    | 0    | 0    |
| FR11 | X    | X    | 0    |
| FR13 | X    | 0    | X    |

The deck concludes that "the design is a decoupled design." The sequence starts with DP12, the air circulation. DP11 and DP13 then follow in either order because neither changes the other FR.

If no row and column order gives a triangle, the design is [coupled](coupled-design.md).

The tool finds the order: `python3 ../../tools/adx.py matrix <file>`.

## Links

- requires: [design matrix](design-matrix.md)
- fixes: [not recognizing a decoupled design](mistake-unrecognized-decoupled.md)
