---
id: design-knowledge
type: equation
title: Design knowledge: KW, KH and KD
summary: Knowledge of what a system must do joins with knowledge of how it works. Each selected DP adds system constraints that limit the next level's requirements.
sources: homay-2026 p5 p6
---

The paper defines three sets of design knowledge.

| Symbol | Meaning |
|--------|---------|
| KW | Knowledge of the "what" that is desired, for example customer preferences and constraints. |
| KH | Knowledge of the "how", for example the candidate DPs when the designer moves between the functional and the physical domain. |
| KD | The total available knowledge: the design knowledge. |
| Csys | The [system constraints](system-constraint.md) that emerge from the chosen DPs. |

```
KW ∪ KH ⊢ KD                 what joined with how yields design knowledge
K'W = KW ∩ Csys              the next what is narrowed by the system constraints
KH ∪ (KW ∩ Csys) ⊢ KD        the design knowledge after that step
```

**How to read the model along the zigzag.**

- [Problem formulation](problem-formulation.md) starts with only the initial KW. The designer uses induction or abduction to obtain this knowledge from customer attributes and input constraints. The result is the set of [essential FRs](essential-fr.md).
- During the "zig" into the physical domain, the designer develops candidate solutions and selects DPs. This adds to KH.
- The "zag" back can add to KH. The selected DPs impose system constraints that limit and add detail to the next "what".
- The designer uses all the knowledge at that level to write a [derived FR](derived-fr.md). An essential FR uses only KW.

**Why it matters.**

KD grows as the designer decomposes the design. Each step limits the what and the how, so fewer decisions remain open. The paper says that this process makes decisions less arbitrary and more certain. It also reduces the "seductive flexibility" of software systems, a term from Booch.

![KW and KH join into KD, and Csys narrows the next KW](../../visuals/knowledge-growth.svg)

The paper gives only the formulas. See [the figure node](fig-knowledge-growth.md) for our drawing.

## Links

- requires: [zigzagging](zigzagging.md), [system constraint](system-constraint.md)
- supports: [ontological asymmetry](ontological-asymmetry.md)
- refines: [bidirectional design](bidirectional-design.md)
