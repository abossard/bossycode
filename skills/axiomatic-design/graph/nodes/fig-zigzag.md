---
id: fig-zigzag
type: figure
title: Figure: zigzagging between the FR tree and the DP tree
summary: An FR tree and a DP tree sit side by side. Numbered arrows set the order. First map a level of FRs to DPs. Then write child FRs from each selected DP.
sources: suh-ch10 s14 s57; homay-2026 p4 p7
skills: axiomatic-decompose
---

![FR tree on the left, DP tree on the right, numbered zig and zag arrows between them](../../visuals/zigzag.svg)

The left panel shows the functional domain and holds the FR tree. The right panel shows the physical domain and holds the DP tree. The two trees form the [FR and DP hierarchy](fr-dp-hierarchy.md). Each FR has one DP at the same place in the other tree. For example, FR12 pairs with DP12.

Follow the numbers to read the order of the work:

1. Zig. Select DP1 and DP2 for FR1 and FR2.
2. Zag. Return to the functional domain. Write FR11 and FR12. They state what DP1 must do, so select DP1 first.
3. Zig. Select DP11 and DP12.
4. Zag. Write FR121 and FR122 from DP12.
5. Zig. Select DP121 and DP122.

A solid arrow marks a zig, and a dashed arrow marks a zag. Each zig includes the design equation. The designer checks the [Independence Axiom](independence-axiom.md) at each level. The drawing stops after three levels. A real decomposition stops when a person can build a DP without more design work.

**What we redraw.** Slide 57 of the deck follows Figure 1.3 in Suh 2001. It shows the two trees in rounded areas with dashed arrows. Slide 14 shows the same idea with a deeper tree. This drawing keeps the two areas and the FR11 and FR12 numbers. It limits the trees to three levels and adds numbers to the arrows.

Section 2.2 of the paper (page 4) tells about the same steps. Fig. 2 (page 7) numbers them. Refer to [essential FR emergence](fig-essential-fr-emergence.md) for its redrawn form.

## Links

- depicts: [zigzagging](zigzagging.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
