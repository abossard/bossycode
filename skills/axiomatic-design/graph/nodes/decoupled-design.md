---
id: decoupled-design
type: concept
title: Decoupled design
summary: A decoupled design has a triangular matrix. Its FRs stay independent when a designer sets the DPs in the order that the triangle gives.
sources: suh-ch10 s12 s15 s22 s66; homay-2026 p3 p5
skills: axiomatic-decompose axiomatic-review
---

Slide 12 gives the matrix of a decoupled design as equation (1.5):

```
        | A11  0   0  |
[A] =   | A21 A22  0  |
        | A31 A32 A33 |
```

DP1 changes all three FRs. DP2 changes FR2 and FR3. DP3 changes only FR3. A designer can meet the FRs one at a time by using one fixed order. The designer sets DP1 for FR1, then DP2 for FR2 while holding DP1, then DP3 for FR3. That order is the [DP sequence](dp-sequence.md).

Slide 22 shows the order in its formulas. Each line uses the results of the lines above it:

```
ΔDP1 = ΔFR1 / A11
ΔDP2 = (ΔFR2 − |A21·ΔDP1|) / A22
ΔDP3 = (ΔFR3 − |A31·ΔDP1| − |A32·ΔDP2|) / A33
```

The subtracted terms show the price of elements off the diagonal. The slide prints them under the title "Coupling decreases the design range and thus robustness". Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

A decoupled design obeys the [Independence Axiom](independence-axiom.md). The paper says that the axiom "ensures that the design is either uncoupled or decoupled" (page 3). It also says that a triangular matrix means a decoupled design (page 5).

Either triangle counts. The deck draws the lower triangle. The paper draws the upper one in its equation 3 (page 5).

The order of FRs and DPs can hide a triangle. The [refrigerator](ex-refrigerator.md) freezer shows a lower triangle only when FR12 and DP12 come first (slide 66). A designer who misses this triangle makes one of the [common mistakes](mistake-unrecognized-decoupled.md).

## Links

- satisfies: [Independence Axiom](independence-axiom.md)
- requires: [DP sequence](dp-sequence.md)
- judged-by: [design matrix](design-matrix.md)
- contrasts-with: [uncoupled design](uncoupled-design.md), [coupled design](coupled-design.md)
