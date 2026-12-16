---
id: v-model
type: method
title: V-model of system design and development
summary: The V-model moves down from customer needs to an FR-DP hierarchy, maps DPs into modules, then integrates physical parts into the detailed system.
sources: suh-ch10 s16
---

Slide 16 has the title "System Design & Development" and the subtitle "V-Model". It shows the design process as a V with ten stations and three captions, but no other text.

Down the left arm: "Build FR-DP hierarchy (Top-down)".

1. Customer needs
2. Set FRs
3. Map to DPs
4. Decompose

At the bottom: "Mapping DPs into physical entities".

5. Set modules

Up the right arm: "Integrate physical entities (Bottom-up)".

6. Identify physical components
7. Set interfaces
8. Construct local assemblies
9. Meet system morphology
10. Detailed system

The rest of the deck covers the left arm. In stations 2 to 4, use [zigzagging](zigzagging.md) to build the [FR and DP hierarchy](fr-dp-hierarchy.md).

The bottom caption distinguishes a DP from a physical part. First, state the DPs in the hierarchy. Then map them to physical entities, or modules. On the right arm, assemble those modules into the system.

The deck also shows the same work in five [design process steps](design-process.md), without a bottom-up arm.

![The V-model with its ten stations and three captions](../../visuals/v-model.svg)

## Links

- requires: [zigzagging](zigzagging.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
- contrasts-with: [design process](design-process.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
