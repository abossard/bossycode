---
id: system-constraint
type: concept
title: System constraint
summary: A system constraint limits lower design levels. It comes from the operating environment or from a DP that the designer selected above.
sources: suh-ch10 s6 s48; homay-2026 p4 p6 p9 p10
skills: axiomatic-decompose
---

Slide 6 gives the definition: "System constraints are constraints imposed by the system in which the design solution must function." Slide 48 lists it as the second of two [constraint](constraint.md) types.

System constraints "arise from the operational environment of the design and reflect decisions made during the design process in the physical domain" (page 4). They "are specific to a given design; they result from design decisions made (i.e., chosen DPs) and are reflected in the derived FRs" (page 9). The paper gives the general rule on page 10: "In principle, all higher level design decisions will result in the generation of system constraints."

There are no system constraints at the start. Add them during [zigzagging](zigzagging.md) when you select a DP and return to the functional domain. They limit what the design must do at the next level. The paper gives this formula (page 6):

```
K'W = KW ∩ Csys
```

Refer to [design knowledge](design-knowledge.md) for the symbols.

When system constraints limit a [derived FR](derived-fr.md), it cannot stay fully [solution-neutral](solution-neutral.md) (page 9).

## Links

- is-a: [constraint](constraint.md)
- contrasts-with: [input constraint](input-constraint.md)
- leads-to: [derived FR](derived-fr.md)
