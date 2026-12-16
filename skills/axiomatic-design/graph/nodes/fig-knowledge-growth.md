---
id: fig-knowledge-growth
type: figure
title: Figure: how design knowledge grows from level to level
summary: Selected DPs add system constraints at each level. The constraints limit the knowledge that states what the design must do at the next level.
sources: homay-2026 p6
skills: axiomatic-formulate axiomatic-decompose
---

![Two rows of boxes: KW joined with KH yields KD, and the system constraints of the chosen DPs narrow the KW of the next level](../../visuals/knowledge-growth.svg)

The paper gives three formulas for [design knowledge](design-knowledge.md) but no figure. Our drawing shows how the formulas apply at two levels of decomposition.

```
KW ∪ KH ⊢ KD
KW′ = KW ∩ Csys
KH ∪ (KW ∩ Csys) ⊢ KD
```

KW is knowledge of what the design must do. KH is knowledge of how it does it. KD joins the two. Csys is the set of [system constraints](system-constraint.md) that follow from the selected DPs.

The top row shows one level. The designer joins KW and KH to get KD.

The arrow from KD shows how the selected DPs constrain KW at the next level. The hatched area shows what the earlier choices rule out. KW′ is what remains.

The bottom row shows the same step with the narrower KW. KD grows because it now includes the constraints.

The blue box shrinks at each level. Fewer choices are open at each step, so later decisions are less arbitrary. The box is widest at the start. The designer has no KH or Csys yet, which makes [problem formulation](problem-formulation.md) hard.

**What comes from the source.** Section 3.2 of the paper (page 6) gives the three formulas and four symbols. The two rows, box widths, and hatching are ours.

## Links

- depicts: [design knowledge](design-knowledge.md), [system constraint](system-constraint.md)
