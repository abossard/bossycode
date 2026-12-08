---
id: v-model
type: method
title: V-model of system design and development
summary: The V-model moves down from customer needs to an FR-DP hierarchy, maps DPs into modules, then integrates physical parts into the detailed system.
sources: suh-ch10 s16
---

Slide 16 has the title "System Design & Development" and the subtitle "V-Model". It draws system work as a V. The picture has ten stations and three captions but no more text.

Left arm, going down. Caption: "Build FR-DP hierarchy (Top-down)".

1. Customer needs
2. Set FRs
3. Map to DPs
4. Decompose

Bottom of the V. Caption: "Mapping DPs into physical entities".

5. Set modules

Right arm, going up. Caption: "Integrate physical entities (Bottom-up)".

6. Identify physical components
7. Set interfaces
8. Construct local assemblies
9. Meet system morphology
10. Detailed system

The rest of the deck covers the left arm of the theory. Stations 2 to 4 form [zigzagging](zigzagging.md). Their result is the [FR and DP hierarchy](fr-dp-hierarchy.md).

The bottom caption separates a DP from a physical part. First, the hierarchy states the DPs. Next, mapping links them to physical entities, or modules. The right arm then builds the system upward from those entities.

The deck's [design process](design-process.md) gives five steps for the same work. It has no bottom-up arm.

![The V-model with its ten stations and three captions](../../visuals/v-model.svg)

## Links

- requires: [zigzagging](zigzagging.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
- contrasts-with: [design process](design-process.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
