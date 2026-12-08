---
id: functional-requirement
type: concept
title: Functional requirement (FR)
summary: A functional requirement states what the design must do. The FR set gives the minimum number of independent requirements for all system functions.
sources: suh-ch10 s6 s14 s17 s28 s48; homay-2026 p3
skills: axiomatic-formulate axiomatic-decompose axiomatic-review
---

The deck states the term on slide 6: "Functional requirements (FRs) are a minimum set of independent requirements that completely characterizes the functional needs of the product (or software, organizations, systems, etc.) in the functional domain. By definition, each FR is independent of every other FR at the time the FRs are established."

Slide 14 gives the short form. An FR is "what we want to achieve", and the FRs are "a minimum set of requirements a system must satisfy."

The definition carries four conditions:

- Minimum means that the set has no requirement that the needs do not call for.
- Independent means that each FR stays independent when the designer writes the set. The [Independence Axiom](independence-axiom.md) tells the selected design to keep that state.
- Complete means that the FRs cover all the functional needs.
- Functional means that an FR states what the design must do. It leaves the how to the [design parameters](design-parameter.md). Slide 28 says that FRs "must be defined in a solution neutral environment". Refer to [solution-neutral](solution-neutral.md).

An FR "must be satisfied within the design range" (slide 17), so a complete FR comes with its [design range](design-range.md).

FRs differ from [constraints](constraint.md). Constraints limit the permitted solutions and "do not have to be independent" (slide 48).

FRs fill the second of the [four domains](four-domains.md) and form a hierarchy. The paper calls the top level the [essential FRs](essential-fr.md) and every lower level the [derived FRs](derived-fr.md). It treats the writing of the top level as a step of its own, [problem formulation](problem-formulation.md).

## Links

- part-of: [four domains](four-domains.md)
- maps-to: [design parameter](design-parameter.md)
- requires: [design range](design-range.md)
- contrasts-with: [constraint](constraint.md)
