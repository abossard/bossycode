---
id: zigzagging
type: method
title: Zigzagging
summary: Alternate between the functional and physical domains. Select a DP for an FR, then return to the functional domain and write its derived FRs.
sources: suh-ch10 s14 s16 s57 s61; homay-2026 p4 p6 p8
skills: axiomatic-decompose
---

Slide 14 calls decomposition "zigzagging": the "process of developing detailed requirements and concepts by moving between functional and physical domain". Slide 57 shows the result: one tree of FRs and one tree of DPs.

The paper gives the steps (page 4):

1. Start with an FR at the current level. At the top, start with an [essential FR](essential-fr.md), for example FR1.
2. Zig. Go to the physical domain and select the DP that meets the FR, for example DP1.
3. Write the [design equation](design-equation.md) and check the [Independence Axiom](independence-axiom.md) "at each level".
4. Zag. Return to the functional domain. Write FR1.1 and FR1.2 "based on the chosen DP1".
5. Follow the same steps for each new FR until "no further breakdown is needed".

Select the DP before you write the child FRs. Use that choice to write each child FR. In the deck's [refrigerator](ex-refrigerator.md), FR1 is to freeze food and DP1 is the freezer section. Slide 61 starts: "Having chosen the DP1, we can now decompose FR1". The three child FRs cover temperature, uniformity, and humidity in the freezer.

The paper calls these children [derived FRs](derived-fr.md). They follow from the selected DPs (page 8).

During the zag, record the [system constraints](system-constraint.md) from the selected DP. These constraints limit what the design must do at the next level (page 6). Refer to [design knowledge](design-knowledge.md).

The result is the [FR and DP hierarchy](fr-dp-hierarchy.md). Zigzagging forms the left arm of the [V-model](v-model.md): set FRs, map to DPs, and decompose (slide 16).

![Zigzagging between the FR tree and the DP tree](../../visuals/zigzag.svg)

## Links

- refines: [mapping](mapping.md)
- requires: [design equation](design-equation.md)
- leads-to: [FR and DP hierarchy](fr-dp-hierarchy.md), [derived FR](derived-fr.md)
- part-of: [V-model](v-model.md)
