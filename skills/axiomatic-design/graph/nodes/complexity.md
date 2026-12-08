---
id: complexity
type: concept
title: Complexity
summary: Complexity measures how hard it is to meet all functional requirements with the necessary certainty. The sources link it to coupling between functional requirements.
sources: suh-ch10 s20 s37; homay-2026 p4 p8 p11 p13
---

Slide 20 gives the deck's view: "The relationship between the FRs determines how difficult it will be to satisfy the FRs within the desired certainty and thus complexity."

The quote links complexity to two facts. Complexity concerns the certainty with which a design meets the FRs. It also concerns the links between the FRs. The task gets harder when the FRs are not independent. The next slides show the reason; refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

Slide 37 lists complexity as one of the parts of [Axiomatic Design](axiomatic-design.md). The deck says no more about it.

The paper refers to Suh's later book, "Complexity: Theory and Applications" (2005), and uses the term in three places:

- A poorly formulated problem leads to a design that is "unacceptable or unnecessarily complex" (page 4).
- Coupling among the [essential FRs](essential-fr.md) "propagates irreversibly through the decomposition, increasing information content and system complexity in the sense defined by axiomatic design and Suh's complexity theory" (page 8, and again on page 13). Refer to [ontological asymmetry](ontological-asymmetry.md).
- Too much detail too early can cause [imaginary complexity](imaginary-complexity.md). The designer lacks knowledge, but the design has no real uncertainty (page 11).

The two sources link complexity with [information content](information-content.md). The deck concerns the certainty of meeting the FRs. The paper names information content and system complexity together.

## Links

- part-of: [Axiomatic Design](axiomatic-design.md)
- contrasts-with: [imaginary complexity](imaginary-complexity.md)
- requires: [functional requirement](functional-requirement.md)
