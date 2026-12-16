---
id: functional-requirement
type: concept
title: Functional requirement (FR)
summary: A functional requirement states what the design must do. The FR set gives the minimum number of independent requirements for all system functions.
sources: suh-ch10 s6 s14 s17 s28 s48; homay-2026 p3
skills: axiomatic-formulate axiomatic-decompose axiomatic-review
---

Slide 6 gives the definition: "Functional requirements (FRs) are a minimum set of independent requirements that completely characterizes the functional needs of the product (or software, organizations, systems, etc.) in the functional domain. By definition, each FR is independent of every other FR at the time the FRs are established."

Slide 14 gives the short form. An FR is "what we want to achieve", and the FRs are "a minimum set of requirements a system must satisfy."

The definition has four conditions:

- Minimum means that the set includes only the FRs necessary to meet the needs.
- Independent means that each FR is independent of the others when the designer writes the set. To obey the [Independence Axiom](independence-axiom.md), keep the FRs independent in the design.
- Complete means that the FRs cover all the functional needs.
- Functional means that an FR states what the design must do. The [design parameters](design-parameter.md) state how. Slide 28 says that FRs "must be defined in a solution neutral environment". Refer to [solution-neutral](solution-neutral.md).

An FR "must be satisfied within the design range" (slide 17). Include a [design range](design-range.md) to complete the FR.

FRs differ from [constraints](constraint.md). Constraints limit the permitted solutions and "do not have to be independent" (slide 48).

FRs occupy the second of the [four domains](four-domains.md) and form a hierarchy. The paper calls the top level the [essential FRs](essential-fr.md) and the lower levels the [derived FRs](derived-fr.md). It calls the step that sets the top level [problem formulation](problem-formulation.md).

## Links

- part-of: [four domains](four-domains.md)
- maps-to: [design parameter](design-parameter.md)
- requires: [design range](design-range.md)
- contrasts-with: [constraint](constraint.md)
