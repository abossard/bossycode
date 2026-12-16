---
id: dp-sequence
type: method
title: DP sequence
summary: Set the DPs in the order of a triangular matrix. Start with the FR whose row has one X, then move down the rows.
sources: suh-ch10 s12 s22 s66
skills: axiomatic-decompose axiomatic-review
---

In a [decoupled design](decoupled-design.md), set the DPs in a fixed order to keep the FRs independent. The lower triangular matrix on slide 12 gives the order:

```
| FR1 |   | A11  0   0  | | DP1 |
| FR2 | = | A21 A22  0  | | DP2 |
| FR3 |   | A31 A32 A33 | | DP3 |
```

1. Row 1 has one X. Set DP1 to meet FR1.
2. Row 2 has entries for DP1 and DP2. Keep DP1 fixed and set DP2 to meet FR2.
3. Row 3 has entries for all three DPs. Keep DP1 and DP2 fixed and set DP3 to meet FR3.

The formulas on slide 22 use the same order. The line for ΔDP2 uses ΔDP1. The line for ΔDP3 uses ΔDP1 and ΔDP2.

If you change DP1 later, it affects FR2 and FR3. Set DP2 and DP3 again. If you change DP3, it affects no other FR.

**Finding the order.** Reorder the rows and columns to find a triangle. Slide 66 puts FR12 and DP12 first for the [refrigerator](ex-refrigerator.md) freezer. This gives a lower triangular matrix:

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X    | 0    | 0    |
| FR11 | X    | X    | 0    |
| FR13 | X    | 0    | X    |

The deck concludes that "the design is a decoupled design." Set DP12, the air circulation, first. Then set DP11 and DP13 in either order. Neither affects the FR for the other.

If no row and column order gives a triangle, the design is [coupled](coupled-design.md).

To find the order, run `python3 ../../tools/adx.py matrix <file>`.

## Links

- requires: [design matrix](design-matrix.md)
- fixes: [not recognizing a decoupled design](mistake-unrecognized-decoupled.md)
