---
id: design-knowledge
type: equation
title: Design knowledge: KW, KH and KD
summary: Knowledge of what a system must do joins with knowledge of how it works. Each selected DP adds system constraints that limit the next level's requirements.
sources: homay-2026 p5 p6
---

The paper puts a designer's knowledge into three sets.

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

- [Problem formulation](problem-formulation.md) starts with only the initial KW. The designer gets this knowledge from customer attributes and input constraints through induction or abduction. The result is the set of [essential FRs](essential-fr.md).
- The "zig" into the physical domain builds KH. The designer forms candidate solutions and selects DPs.
- The "zag" back can add to KH. The selected DPs bring system constraints. Those constraints limit the next "what" and add detail to it.
- A [derived FR](derived-fr.md) thus uses all the design knowledge at its level. An essential FR does not.

**Why it matters.**

KD grows step by step as the designer decomposes the design. Each step limits the what and the how, so fewer decisions stay open. The paper says that this growth curbs arbitrary work. It also decreases the "seductive flexibility" of software systems, a term that the paper takes from Booch. Certainty in the design decisions grows as the design advances.

![KW and KH join into KD, and Csys narrows the next KW](../../visuals/knowledge-growth.svg)

The paper gives formulas only. We drew the figure ([figure node](fig-knowledge-growth.md)).

## Links

- requires: [zigzagging](zigzagging.md), [system constraint](system-constraint.md)
- supports: [ontological asymmetry](ontological-asymmetry.md)
- refines: [bidirectional design](bidirectional-design.md)
