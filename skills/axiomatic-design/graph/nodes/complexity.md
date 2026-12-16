---
id: complexity
type: concept
title: Complexity
summary: Complexity measures how hard it is to meet all functional requirements with the necessary certainty. The sources link it to coupling between functional requirements.
sources: suh-ch10 s20 s37; homay-2026 p4 p8 p11 p13
---

Slide 20 connects complexity with FRs: "The relationship between the FRs determines how difficult it will be to satisfy the FRs within the desired certainty and thus complexity."

When FRs are not independent, it is harder to meet them with the required certainty. The next slides show why; refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

Slide 37 lists complexity as part of [Axiomatic Design](axiomatic-design.md). The deck gives no more detail.

The paper cites Suh's later book, "Complexity: Theory and Applications" (2005), and describes complexity in three places:

- Poor problem formulation can produce a design that is "unacceptable or unnecessarily complex" (page 4).
- Coupling among the [essential FRs](essential-fr.md) "propagates irreversibly through the decomposition, increasing information content and system complexity in the sense defined by axiomatic design and Suh's complexity theory" (page 8, and again on page 13). Refer to [ontological asymmetry](ontological-asymmetry.md).
- Too much detail too early can cause [imaginary complexity](imaginary-complexity.md). The designer lacks knowledge, but the design has no real uncertainty (page 11).

Both sources link complexity with [information content](information-content.md). The deck discusses the certainty of meeting FRs. The paper links higher information content with higher system complexity.

## Links

- part-of: [Axiomatic Design](axiomatic-design.md)
- contrasts-with: [imaginary complexity](imaginary-complexity.md)
- requires: [functional requirement](functional-requirement.md)
