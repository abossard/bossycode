---
id: zigzagging
type: method
title: Zigzagging
summary: Alternate between the functional and physical domains. Select a DP for an FR, then return to the functional domain and write its derived FRs.
sources: suh-ch10 s14 s16 s57 s61; homay-2026 p4 p6 p8
skills: axiomatic-decompose
---

Slide 14 calls decomposition "zigzagging" and states that it is the "process of developing detailed requirements and concepts by moving between functional and physical domain". Slide 57 shows the result: one tree of FRs and one tree of DPs.

The paper gives the steps (page 4):

1. Take an FR at the current level. At the top, this is an [essential FR](essential-fr.md), for example FR1.
2. Zig. Go to the physical domain and select the DP that meets it, DP1.
3. Write the [design equation](design-equation.md) for this level and check the [Independence Axiom](independence-axiom.md). The paper asks for this "at each level".
4. Zag. Return to the functional domain and write the sub-requirements, FR1.1 and FR1.2, "based on the chosen DP1".
5. Do these steps again for each new FR, until "no further breakdown is needed".

A team cannot decompose FRs alone because each child FR comes from the selected DP. The deck's [refrigerator](ex-refrigerator.md) shows this. FR1 states that the system must freeze food, and DP1 is the freezer section. Slide 61 starts: "Having chosen the DP1, we can now decompose FR1". The three child FRs cover the temperature, uniformity, and humidity of that section.

The paper calls these children [derived FRs](derived-fr.md). Their content comes from the selected DPs (page 8).

The zag also adds knowledge. The paper says that the designer records the [system constraints](system-constraint.md) from the selected DP. Those constraints limit what the next level can ask for (page 6). Refer to [design knowledge](design-knowledge.md).

The outcome is the [FR and DP hierarchy](fr-dp-hierarchy.md). In the deck's [V-model](v-model.md), zigzagging is the left arm: set FRs, map to DPs, and decompose (slide 16).

![Zigzagging between the FR tree and the DP tree](../../visuals/zigzag.svg)

## Links

- refines: [mapping](mapping.md)
- requires: [design equation](design-equation.md)
- leads-to: [FR and DP hierarchy](fr-dp-hierarchy.md), [derived FR](derived-fr.md)
- part-of: [V-model](v-model.md)
