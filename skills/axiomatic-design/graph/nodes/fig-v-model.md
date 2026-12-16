---
id: fig-v-model
type: figure
title: Figure: system design and development as a V
summary: Ten stations form a V. The left arm builds the FR-DP hierarchy from the top. The bottom sets modules. The right arm joins physical parts from the bottom.
sources: suh-ch10 s16
skills: axiomatic-decompose
---

![A V of ten stations from customer needs down to define modules and up to the detailed system](../../visuals/v-model.svg)

Read the V from the top left to the bottom. Then read from the bottom to the top right.

On the left arm, the designer works in the functional and physical domains:

1. Start from the customer needs.
2. Set the FRs.
3. Map the FRs to DPs.
4. Decompose the FRs and DPs.

The deck labels this arm "Build FR-DP hierarchy (Top-down)". The designer uses [zigzagging](zigzagging.md) for this work.

The fifth station is at the bottom: "Define modules", with the caption "Mapping DPs into physical entities". The designer maps the leaf DPs to parts that a person can build.

On the right arm, the designer joins the parts:

6. Identify physical components.
7. Set interfaces.
8. Construct local assemblies.
9. Set the physical form of the system.
10. Set the final details.

The deck labels this arm "Integrate physical entities (Bottom-up)".

Blue boxes mark steps that create FRs and DPs. Orange boxes mark steps that involve physical entities. The two grey boxes mark the start and end.

**What we redraw.** Slide 16 has the title "System Design & Development" and the subtitle "V-Model". It labels stations along two sloping lines. We put each station in a box and keep the order, the three captions, and the two directions.

The slide has no other text. The explanations are ours. Refer to [V-model](v-model.md) for the method.

## Links

- depicts: [V-model](v-model.md)
