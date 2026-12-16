---
id: fig-matrix-forms
type: figure
title: Figure: three forms of the design matrix
summary: Three 3 by 3 design matrices show uncoupled, decoupled, and coupled designs. Their forms set the order for changes to design parameters.
sources: suh-ch10 s12 s15 s22; homay-2026 p5
skills: axiomatic-decompose axiomatic-review
---

![Three design matrices with FR rows and DP columns: uncoupled, decoupled and coupled](../../visuals/matrix-forms.svg)

Each grid is a [design matrix](design-matrix.md), with one FR per row and one DP per column. X means that a change to the DP changes the FR. 0 means that it does not.

- **Uncoupled.** Only the diagonal has X marks. Each FR has one DP, so you can set the DPs in any order. Refer to [uncoupled design](uncoupled-design.md).
- **Decoupled.** The X marks form a triangle. DP1 also changes FR2 and FR3. Set DP1 first so that DP2 can correct FR2 without changing FR1 again. The repository calls the fixed order DP1, DP2, DP3 the [DP sequence](dp-sequence.md). Refer to [decoupled design](decoupled-design.md).
- **Coupled.** X marks appear above and below the diagonal. In this example, no order works: the last setting changes an FR that an earlier setting already met. Refer to [coupled design](coupled-design.md).

The colours reinforce what the positions show. A green X on the diagonal pairs a DP with its FR. An orange X marks a side effect that the correct order accounts for. A red, hatched X marks a side effect that no order can account for.

**What we redraw.** Slide 12 shows the three forms with elements A11 to A33. Its only label for the coupled case is "all other design matrices". Slide 15 shows 2 by 2 matrices with X and O. The equations on slide 22 give the order.

Equation 3 in the paper (page 5) gives the coupled example. The paper uses an upper triangle for the decoupled matrix. The deck uses a lower triangle. Either form shows a decoupled design. This drawing uses the deck's form, with our cell colours and legend.

## Links

- depicts: [design matrix](design-matrix.md), [uncoupled design](uncoupled-design.md), [decoupled design](decoupled-design.md), [coupled design](coupled-design.md), [DP sequence](dp-sequence.md)
