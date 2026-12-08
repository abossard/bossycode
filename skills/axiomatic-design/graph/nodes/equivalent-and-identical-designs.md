---
id: equivalent-and-identical-designs
type: concept
title: Equivalent and identical designs
summary: Equivalent designs meet the same top-level FRs but use different hierarchies. Identical designs meet the same FRs and use the same hierarchy.
sources: suh-ch10 s58; homay-2026 p3 p8
---

Slide 58 sets the two terms.

Equivalent design: "When two different designs satisfy the same set of the highest-level FRs but have different hierarchical architecture, the designs are defined to be equivalent designs."

Identical design: "When two different designs satisfy the same set of FRs and have the identical design architecture, the designs are defined to be identical designs."

| | Top-level FRs | Hierarchy |
|---|---|---|
| Equivalent | the same | different |
| Identical | the same | the same |

The difference sits in the [FR and DP hierarchy](fr-dp-hierarchy.md). Two designers can start with the same top FRs and select different DPs. During [zigzagging](zigzagging.md), the DPs give different derived FRs. Those FRs form different trees, and the designs are equivalent.

The paper states the same point. Different designers "may generate different design solutions for the same set of FRs", and this variability "does not extend to the essential FRs themselves" (page 8). Refer to [designer invariance](designer-invariance.md).

Equivalent designs form the set that the [Information Axiom](information-axiom.md) compares. The paper says that the axiom selects the best "among candidate designs (i.e., sets of DPs)" (page 3).

## Links

- requires: [FR and DP hierarchy](fr-dp-hierarchy.md)
- supports: [designer invariance](designer-invariance.md)
