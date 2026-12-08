---
id: independence-axiom
type: axiom
title: Independence Axiom (Axiom 1)
summary: Keep the functional requirements independent. A design obeys this axiom when a change to one DP keeps each other FR inside its design range.
sources: suh-ch10 s8 s14 s15 s22 s23; homay-2026 p3 p4
skills: axiomatic-decompose axiomatic-review
---

The first axiom reads: "Maintain the independence of the functional requirements (FRs)." (deck, slide 8)

When the designer writes the FRs, each FR is independent of the others by definition. The axiom tells the designer to select [design parameters](design-parameter.md) that keep that state. After the mapping, the designer must be able to change one FR through its DP without changing another FR.

The [design matrix](design-matrix.md) shows whether a design keeps this independence. A diagonal matrix ([uncoupled](uncoupled-design.md)) and a triangular matrix ([decoupled](decoupled-design.md)) obey the axiom. Each other matrix ([coupled](coupled-design.md)) breaks it. The paper says the same: the axiom "ensures that the design is either uncoupled or decoupled" (page 3).

The axiom must hold at each level of the [FR and DP hierarchy](fr-dp-hierarchy.md). The designer writes the design equation at each level while [zigzagging](zigzagging.md). The paper says that the axiom can check a design, but it cannot help with the first FRs. Refer to [problem formulation](problem-formulation.md) for that step.

The designer applies this axiom before the [Information Axiom](information-axiom.md). The second axiom ranks the designs that obey the first axiom.

## Links

- judged-by: [design matrix](design-matrix.md)
- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
- contrasts-with: [Information Axiom](information-axiom.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
