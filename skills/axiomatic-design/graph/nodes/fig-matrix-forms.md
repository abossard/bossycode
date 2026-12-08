---
id: fig-matrix-forms
type: figure
title: Figure: three forms of the design matrix
summary: Three 3 by 3 design matrices show uncoupled, decoupled, and coupled designs. Their forms set the order for changes to design parameters.
sources: suh-ch10 s12 s15 s22; homay-2026 p5
skills: axiomatic-decompose axiomatic-review
---

![Three design matrices with FR rows and DP columns: uncoupled, decoupled and coupled](../../visuals/matrix-forms.svg)

Each grid is a [design matrix](design-matrix.md). A row holds an FR, and a column holds a DP. An X shows that a DP change changes the FR. A 0 shows that the DP change does not change the FR.

- **Uncoupled.** The X marks sit only on the diagonal. Each FR has one DP, so the designer can set the DPs in any order. Refer to [uncoupled design](uncoupled-design.md).
- **Decoupled.** The X marks fill a triangle, and DP1 also changes FR2 and FR3. Set DP1 first so that DP2 can correct FR2 without changing FR1 again. The repository calls the fixed order DP1, DP2, DP3 the [DP sequence](dp-sequence.md). Refer to [decoupled design](decoupled-design.md).
- **Coupled.** X marks sit on the two sides of the diagonal. A designer who sets a DP last changes an FR that an earlier DP met, so no order works. Refer to [coupled design](coupled-design.md).

The colours match the information from the positions. A green X on the diagonal marks the DP that the designer selects for that FR. An orange X marks a side effect that the order absorbs. A red, hatched X marks a side effect that no order absorbs.

**What we redraw.** Slide 12 of the deck shows the three forms with elements A11 to A33. It uses only "all other design matrices" for the coupled case. Slide 15 shows 2 by 2 matrices with X and O. The equations on slide 22 give the order.

Eq. 3 in the paper (page 5) gives the coupled example. The paper draws the decoupled matrix as an upper triangle, and the deck draws it as a lower triangle. Each triangle shows a decoupled design. This drawing uses the deck's form. We selected the cell colours and the legend.

## Links

- depicts: [design matrix](design-matrix.md), [uncoupled design](uncoupled-design.md), [decoupled design](decoupled-design.md), [coupled design](coupled-design.md), [DP sequence](dp-sequence.md)
