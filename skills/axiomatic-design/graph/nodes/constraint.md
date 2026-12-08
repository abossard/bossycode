---
id: constraint
type: concept
title: Constraint (C)
summary: A constraint is a limit or condition on permitted design solutions. Constraints come in two types, input and system. They do not need to stay independent.
sources: suh-ch10 s6 s41 s48; homay-2026 p4 p9
skills: axiomatic-formulate axiomatic-decompose
---

The deck gives the term on slide 6: "Constraints (Cs) are bounds on acceptable solutions."

Slide 48 tells how constraints differ from [functional requirements](functional-requirement.md): they "provide the bounds on the acceptable design solutions and differ from the FRs in that they do not have to be independent."

There are two kinds (slides 6 and 48):

- An [input constraint](input-constraint.md) comes from the design task.
- A [system constraint](system-constraint.md) comes from the system in which the solution must work.

The [design process](design-process.md) places constraints around synthesis. The designer meets the FRs with DPs "within given constraints" (slide 41).

The paper calls constraints "the limiting values, conditions, or bounds on acceptable solutions" (page 4). It ties each type to a place in the design. Input constraints come from the customer domain. Each candidate design must obey them. Selected DPs create system constraints, and lower-level FRs take in those constraints (page 9).

For the software view, refer to [constraints in software](sw-constraints.md).

## Links

- contrasts-with: [functional requirement](functional-requirement.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
