---
id: independence-axiom
type: axiom
title: Independence Axiom (Axiom 1)
summary: Keep the functional requirements independent. A design obeys this axiom when a change to one DP keeps each other FR inside its design range.
sources: suh-ch10 s8 s14 s15 s22 s23; homay-2026 p3 p4
skills: axiomatic-decompose axiomatic-review
---

The first axiom reads: "Maintain the independence of the functional requirements (FRs)." (deck, slide 8)

The FRs are independent when the designer sets them. Select [design parameters](design-parameter.md) that keep them independent. After mapping, you must be able to adjust each FR through its DP without disturbing the other FRs.

Use the [design matrix](design-matrix.md) to check independence. A diagonal matrix is [uncoupled](uncoupled-design.md). A triangular matrix is [decoupled](decoupled-design.md) and meets the axiom when you set the DPs in order. If no order gives either form, the design is [coupled](coupled-design.md). The axiom "ensures that the design is either uncoupled or decoupled" (page 3).

Check the axiom at each level of the [FR and DP hierarchy](fr-dp-hierarchy.md). Write the design equation at each level while [zigzagging](zigzagging.md). The paper says that the axiom checks the design but does not tell you how to find the first FRs. Refer to [problem formulation](problem-formulation.md) for that step.

Apply this axiom before the [Information Axiom](information-axiom.md). The second axiom ranks the designs that pass the first.

## Links

- judged-by: [design matrix](design-matrix.md)
- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
- contrasts-with: [Information Axiom](information-axiom.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
