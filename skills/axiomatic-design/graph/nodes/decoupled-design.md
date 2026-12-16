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

DP1 affects all three FRs. DP2 affects FR2 and FR3. DP3 affects only FR3. To meet the FRs one at a time, set DP1 for FR1 first. Then set DP2 for FR2 without changing DP1. Set DP3 for FR3 last. This order is the [DP sequence](dp-sequence.md).

Slide 22 gives the formulas in this order. Each formula after the first uses results from earlier lines:

```
ΔDP1 = ΔFR1 / A11
ΔDP2 = (ΔFR2 − |A21·ΔDP1|) / A22
ΔDP3 = (ΔFR3 − |A31·ΔDP1| − |A32·ΔDP2|) / A33
```

The terms that the formulas subtract show how elements off the diagonal reduce permitted variation. The slide uses the title "Coupling decreases the design range and thus robustness". Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

A decoupled design obeys the [Independence Axiom](independence-axiom.md). The paper says that the axiom "ensures that the design is either uncoupled or decoupled" (page 3). It also says that a triangular matrix means a decoupled design (page 5).

Either triangular form is decoupled. The deck shows a lower triangular matrix. The paper shows an upper triangular matrix in equation 3 (page 5).

The order of FRs and DPs can hide a triangle. The matrix for the [refrigerator](ex-refrigerator.md) freezer is lower triangular only when FR12 and DP12 come first (slide 66). Missing this form is one of the [common mistakes](mistake-unrecognized-decoupled.md).

## Links

- satisfies: [Independence Axiom](independence-axiom.md)
- requires: [DP sequence](dp-sequence.md)
- judged-by: [design matrix](design-matrix.md)
- contrasts-with: [uncoupled design](uncoupled-design.md), [coupled design](coupled-design.md)
