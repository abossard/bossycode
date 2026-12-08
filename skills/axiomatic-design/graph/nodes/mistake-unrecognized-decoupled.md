---
id: mistake-unrecognized-decoupled
type: pitfall
title: Mistake ii: not recognizing a decoupled design
summary: A design matrix can look coupled when its rows and columns use a poor order. Reorder the matrix to find the triangle and the fixed DP order.
sources: suh-ch10 s22 s66 s81
skills: axiomatic-review
---

Slide 81 names the mistake in four words: "Not Recognizing a Decoupled Design". The deck says no more at that point. The [refrigerator example](ex-refrigerator.md) shows the mistake.

The freezer has three FRs and three DPs. Slide 66 gives the relations. The index order gives this matrix:

|      | DP11 | DP12 | DP13 |
|------|------|------|------|
| FR11 | X    | X    | 0    |
| FR12 | 0    | X    | 0    |
| FR13 | 0    | X    | X    |

One X sits above the diagonal, and one sits below it. The matrix is neither diagonal nor triangular in this order. It looks like a [coupled design](coupled-design.md).

Slide 66 writes the same relations with FR12 and DP12 first:

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X    | 0    | 0    |
| FR11 | X    | X    | 0    |
| FR13 | X    | 0    | X    |

Now the matrix is lower triangular. The deck concludes: "Equation (a) indicates that the design is a decoupled design." The deck prints only this second matrix. The first matrix above has the same content in index order.

A designer who misses the triangle makes one of two errors. The designer rejects a design that obeys the [Independence Axiom](independence-axiom.md). Or the designer keeps the design and sets the DPs in a wrong order.

Each setting then changes an FR that already met its range. In a [decoupled design](decoupled-design.md), the order belongs to the design (slide 22).

**Check.** Before you call a design coupled, try to reorder the matrix rows and columns into a triangle. The graph calls this fixed order a [DP sequence](dp-sequence.md). That node gives the method and tool.

## Links

- part-of: [common mistakes](common-mistakes.md)
- contrasts-with: [coupled design](coupled-design.md)
- requires: [design matrix](design-matrix.md)
