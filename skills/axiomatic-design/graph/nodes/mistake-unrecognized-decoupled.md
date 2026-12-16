---
id: mistake-unrecognized-decoupled
type: pitfall
title: Mistake ii: not recognizing a decoupled design
summary: A design matrix can look coupled when its rows and columns use a poor order. Reorder the matrix to find the triangle and the fixed DP order.
sources: suh-ch10 s22 s66 s81
skills: axiomatic-review
---

Slide 81 lists "Not Recognizing a Decoupled Design" without explanation. The [refrigerator example](ex-refrigerator.md) shows how the mistake can occur.

The freezer has three FRs and three DPs. Here are the relations from slide 66 in index order:

|      | DP11 | DP12 | DP13 |
|------|------|------|------|
| FR11 | X    | X    | 0    |
| FR12 | 0    | X    | 0    |
| FR13 | 0    | X    | X    |

One X is above the diagonal, and one is below it. In this order the matrix is neither diagonal nor triangular, so the design appears [coupled](coupled-design.md).

Slide 66 writes the same relations with FR12 and DP12 first:

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X    | 0    | 0    |
| FR11 | X    | X    | 0    |
| FR13 | X    | 0    | X    |

The matrix is now lower triangular. The deck concludes: "Equation (a) indicates that the design is a decoupled design." The deck shows only this second matrix. The first shows the same relations in index order.

If you miss the triangle, you can reject a design that obeys the [Independence Axiom](independence-axiom.md). Or you can keep the design but set the DPs in the wrong order.

A setting out of order can change an FR that was already within its range. The order is part of a [decoupled design](decoupled-design.md) (slide 22).

**Check.** Before you call a design coupled, check whether you can reorder the rows and columns to form a triangle. Refer to [DP sequence](dp-sequence.md) for the method and tool to find the fixed order.

## Links

- part-of: [common mistakes](common-mistakes.md)
- contrasts-with: [coupled design](coupled-design.md)
- requires: [design matrix](design-matrix.md)
