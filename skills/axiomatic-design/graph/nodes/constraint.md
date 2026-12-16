---
id: constraint
type: concept
title: Constraint (C)
summary: A constraint is a limit or condition on permitted design solutions. Constraints come in two types, input and system. They do not need to stay independent.
sources: suh-ch10 s6 s41 s48; homay-2026 p4 p9
skills: axiomatic-formulate axiomatic-decompose
---

Slide 6 defines constraints: "Constraints (Cs) are bounds on acceptable solutions."

Slide 48 compares constraints with [functional requirements](functional-requirement.md): they "provide the bounds on the acceptable design solutions and differ from the FRs in that they do not have to be independent."

There are two kinds (slides 6 and 48):

- An [input constraint](input-constraint.md) comes from the design task.
- A [system constraint](system-constraint.md) comes from the system in which the solution must work.

During synthesis in the [design process](design-process.md), the designer meets the FRs with DPs "within given constraints" (slide 41).

The paper calls constraints "the limiting values, conditions, or bounds on acceptable solutions" (page 4). Input constraints come from the customer domain and apply to every candidate design. The selected DPs create system constraints that apply to lower-level FRs (page 9).

For the software view, refer to [constraints in software](sw-constraints.md).

## Links

- contrasts-with: [functional requirement](functional-requirement.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
