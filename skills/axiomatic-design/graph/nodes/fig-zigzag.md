---
id: fig-zigzag
type: figure
title: Figure: zigzagging between the FR tree and the DP tree
summary: An FR tree and a DP tree sit side by side. Numbered arrows set the order. First map a level of FRs to DPs. Then write child FRs from each selected DP.
sources: suh-ch10 s14 s57; homay-2026 p4 p7
skills: axiomatic-decompose
---

![FR tree on the left, DP tree on the right, numbered zig and zag arrows between them](../../visuals/zigzag.svg)

The left panel shows the FR tree in the functional domain. The right panel shows the DP tree in the physical domain. Together they form the [FR and DP hierarchy](fr-dp-hierarchy.md). Each FR pairs with the DP at the same position in the other tree. For example, FR12 pairs with DP12.

Follow the numbered arrows:

1. Zig. Select DP1 and DP2 for FR1 and FR2.
2. Zag. Return to the functional domain. Use the DP1 choice to write FR11 and FR12. They state what DP1 must do.
3. Zig. Select DP11 and DP12.
4. Zag. Write FR121 and FR122 from DP12.
5. Zig. Select DP121 and DP122.

A solid arrow marks a zig. A dashed arrow marks a zag. Each zig includes the design equation. Check the [Independence Axiom](independence-axiom.md) at each level. The drawing stops at three levels. In practice, end a branch when you can build its DP without more design work.

**What we redraw.** Slide 57 of the deck follows Figure 1.3 in Suh 2001. It shows the two trees in rounded areas with dashed arrows. Slide 14 shows the same idea with a deeper tree. This drawing keeps the two areas and the FR11 and FR12 numbers. It limits the trees to three levels and adds numbers to the arrows.

Section 2.2 of the paper (page 4) gives the same steps. Figure 2 (page 7) numbers them. Refer to [essential FR emergence](fig-essential-fr-emergence.md) for our drawing.

## Links

- depicts: [zigzagging](zigzagging.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
