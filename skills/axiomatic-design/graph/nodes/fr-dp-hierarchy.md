---
id: fr-dp-hierarchy
type: concept
title: FR and DP hierarchy
summary: Zigzagging builds two trees. The functional domain holds the FR tree, and the physical domain holds the DP tree. Each FR has one DP at every level.
sources: suh-ch10 s14 s15 s57 s67; homay-2026 p4 p7
skills: axiomatic-decompose
---

[Zigzagging](zigzagging.md) builds two trees. Slide 14 calls them the "hierarchical FR-DP structure". Slide 57 shows them side by side: FRs in the functional domain and DPs in the physical domain.

The tree of slide 57:

```
FR                          DP
├─ FR1                      ├─ DP1
│  ├─ FR11                  │  ├─ DP11
│  └─ FR12                  │  └─ DP12
│     ├─ FR121              │     ├─ DP121
│     ├─ FR122              │     ├─ DP122
│     └─ FR123              │     └─ DP123
│        ├─ FR1231          │        ├─ DP1231
│        └─ FR1232          │        └─ DP1232
└─ FR2                      └─ DP2
```

The figures show three properties:

- The trees mirror each other. Each FR has one DP with the same index.
- Branches can end at different depths. End a branch when "no further breakdown is needed" (paper, page 4). On slide 57, FR2 and FR11 have no children.
- The index shows the position. Add one digit to the parent index for each child. FR12 is the second child of FR1. The paper uses dots for the same numbers: FR1.1 and FR1.2 (page 7).

The [essential FRs](essential-fr.md) "appear at the very top" (page 7). Each FR below them is a [derived FR](derived-fr.md).

Each level has its own [design matrix](design-matrix.md). Slide 67 uses the leaves to build one matrix for the whole design. It shows the five leaf FRs and DPs of the [refrigerator](ex-refrigerator.md).

Two designs with the same top FRs and different trees are [equivalent designs](equivalent-and-identical-designs.md).

Slide 15 shows a small probability curve under each leaf and one at the top, with no text about the curves.

## Links

- requires: [zigzagging](zigzagging.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
