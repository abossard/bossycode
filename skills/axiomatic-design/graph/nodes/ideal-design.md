---
id: ideal-design
type: concept
title: Ideal design
summary: An ideal design has as many DPs as FRs and obeys the Independence Axiom. Equal counts alone do not make a design ideal.
sources: suh-ch10 s57 s71 s72
skills: axiomatic-decompose axiomatic-review
---

Slide 72 gives the third case under "Case 3: Number of DPs = Number of FRs: Ideal Design". It states: "When the number of FRs and DPs are the same, the design is an ideal design, provided that the Independence Axiom is satisfied." It cites "Theorem 4 in Appendix 1-A" of Suh's book without giving the theorem.

The definition has two conditions:

1. Each FR has one DP, so the counts match.
2. The [Independence Axiom](independence-axiom.md) holds, so the [design matrix](design-matrix.md) is diagonal or triangular.

A full square matrix meets the first condition but fails the second. It is a [coupled design](coupled-design.md).

The title of slides 71 and 72 calls the classification "a matter of relative numbers of DPs and FRs":

| DPs compared with FRs | Name | Independence |
|-----------------------|------|--------------|
| fewer | coupled | always violated ([Theorem 1](theorem-1-insufficient-dps.md)) |
| more | [redundant](redundant-design.md) | may or may not be violated (Theorem 3) |
| equal | ideal | must be shown by the matrix (Theorem 4) |

The trees from [zigzagging](zigzagging.md) have equal counts. On slide 57, each FR pairs with exactly one DP with the same index.

## Links

- satisfies: [Independence Axiom](independence-axiom.md)
- requires: [design matrix](design-matrix.md)
- contrasts-with: [redundant design](redundant-design.md), [Theorem 1](theorem-1-insufficient-dps.md)
