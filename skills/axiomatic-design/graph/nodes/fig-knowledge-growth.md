---
id: fig-knowledge-growth
type: figure
title: Figure: how design knowledge grows from level to level
summary: Selected DPs add system constraints at each level. The constraints limit the knowledge that states what the design must do at the next level.
sources: homay-2026 p6
skills: axiomatic-formulate axiomatic-decompose
---

![Two rows of boxes: KW joined with KH yields KD, and the system constraints of the chosen DPs narrow the KW of the next level](../../visuals/knowledge-growth.svg)

The paper tells about [design knowledge](design-knowledge.md) with three formulas and no figure. This drawing is ours. It places the formulas at two levels of decomposition.

```
KW ∪ KH ⊢ KD
KW′ = KW ∩ Csys
KH ∪ (KW ∩ Csys) ⊢ KD
```

KW names the knowledge that states what the design must do. KH names the knowledge that states how the design does it. KD names the knowledge that joins them. Csys names the [system constraints](system-constraint.md) that come from DPs that a designer selects.

The top row shows one level. The designer joins KW and KH to get KD.

The arrow from KD carries the system constraints of the selected DPs to the next level. There, they remove a part of KW. The hatched part shows what earlier selections rule out. KW′ names the part that remains.

The bottom row does the step again with the limited KW. The KD on the right has grown because it now holds the constraints.

The blue box shrinks at each level. Each level leaves fewer free selections, which keeps later design decisions from becoming arbitrary. At the first step, the box has its greatest width. The designer has no KH and no Csys, so [problem formulation](problem-formulation.md) is hard.

**What comes from the source.** Section 3.2 of the paper (page 6) gives the three formulas and the four symbols. We set the two rows, the box widths, and the hatched part to show them.

## Links

- depicts: [design knowledge](design-knowledge.md), [system constraint](system-constraint.md)
