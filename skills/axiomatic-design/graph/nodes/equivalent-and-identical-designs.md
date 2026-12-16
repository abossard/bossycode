---
id: equivalent-and-identical-designs
type: concept
title: Equivalent and identical designs
summary: Equivalent designs meet the same top-level FRs but use different hierarchies. Identical designs meet the same FRs and use the same hierarchy.
sources: suh-ch10 s58; homay-2026 p3 p8
---

Slide 58 defines both terms.

Equivalent design: "When two different designs satisfy the same set of the highest-level FRs but have different hierarchical architecture, the designs are defined to be equivalent designs."

Identical design: "When two different designs satisfy the same set of FRs and have the identical design architecture, the designs are defined to be identical designs."

| | Top-level FRs | Hierarchy |
|---|---|---|
| Equivalent | the same | different |
| Identical | the same | the same |

The [FR and DP hierarchy](fr-dp-hierarchy.md) distinguishes the two. Two designers can start with the same top-level FRs and select different DPs. As they use [zigzagging](zigzagging.md), they get different derived FRs. The resulting trees differ, so the designs are equivalent, not identical.

The paper says that different designers "may generate different design solutions for the same set of FRs" but that this variability "does not extend to the essential FRs themselves" (page 8). Refer to [designer invariance](designer-invariance.md).

The [Information Axiom](information-axiom.md) compares equivalent designs. The paper says that it selects the best "among candidate designs (i.e., sets of DPs)" (page 3).

## Links

- requires: [FR and DP hierarchy](fr-dp-hierarchy.md)
- supports: [designer invariance](designer-invariance.md)
