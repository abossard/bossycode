---
id: system-constraint
type: concept
title: System constraint
summary: A system constraint limits lower design levels. It comes from the operating environment or from a DP that the designer selected above.
sources: suh-ch10 s6 s48; homay-2026 p4 p6 p9 p10
skills: axiomatic-decompose
---

The deck gives the term on slide 6: "System constraints are constraints imposed by the system in which the design solution must function." Slide 48 lists it as the second of two [constraint](constraint.md) types.

The paper states where this constraint comes from. System constraints "arise from the operational environment of the design and reflect decisions made during the design process in the physical domain" (page 4). They "are specific to a given design; they result from design decisions made (i.e., chosen DPs) and are reflected in the derived FRs" (page 9). The paper states the general rule on page 10: "In principle, all higher level design decisions will result in the generation of system constraints."

A system constraint is absent at the start of a design. It appears during [zigzagging](zigzagging.md), each time the designer selects a DP and returns to the functional domain. The paper writes the effect as a formula (page 6). At the next level, system constraints limit the earlier knowledge of what the design must do.

```
K'W = KW ∩ Csys
```

The graph gives the term meanings in [design knowledge](design-knowledge.md).

The lower levels have one consequence. System constraints limit a [derived FR](derived-fr.md), so that FR cannot stay fully [solution-neutral](solution-neutral.md) (page 9).

## Links

- is-a: [constraint](constraint.md)
- contrasts-with: [input constraint](input-constraint.md)
- leads-to: [derived FR](derived-fr.md)
