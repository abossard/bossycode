---
id: input-constraint
type: concept
title: Input constraint
summary: A constraint comes with the starting design specifications. Each candidate design must obey it. The paper says that the essential FRs absorb it during problem formulation.
sources: suh-ch10 s6 s48; homay-2026 p4 p9 p10
skills: axiomatic-formulate
---

Slide 6 states the term: "Input constraints are imposed as part of the design specifications." Slide 48 lists it as the first of the two kinds of [constraint](constraint.md).

The paper says the same in more words. Input constraints are "specific to the design goals, are imposed through design specifications and must be satisfied by all proposed designs" (page 4).

The paper then says where they belong. Input constraints "are defined in the customer domain and will be part of the essential FRs" (page 9). The [essential FRs](essential-fr.md) absorb them during [problem formulation](problem-formulation.md). The paper says that "delaying their capture to a later stage could result in poor problem formulation." Refer to [acceptance of essential FRs](fr-acceptance.md) for the method.

The paper's [tank level example](ex-tank-level.md) shows one. The customer wants the system to report the level continuously. Thus, "continuous execution" is the input constraint, and it goes into the FR: "Measure the tank level continuously within 10 ms to 50 ms." (page 10)

The paper gives one more instruction. Optimize the input constraints before problem formulation because they can change the count and quality of the essential FRs (page 10).

## Links

- is-a: [constraint](constraint.md)
- contrasts-with: [system constraint](system-constraint.md)
