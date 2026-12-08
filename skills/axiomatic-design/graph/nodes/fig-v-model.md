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

The deck labels this arm "Build FR-DP hierarchy (Top-down)". The method in [zigzagging](zigzagging.md) covers this work.

The bottom holds the fifth station, "Define modules", with the caption "Mapping DPs into physical entities". The designer assigns the leaf DPs to parts that a person can build.

On the right arm, the designer joins the parts:

6. Identify physical components.
7. Set interfaces.
8. Construct local assemblies.
9. Give the system its physical form.
10. Give the final system details.

The deck labels this arm "Integrate physical entities (Bottom-up)".

The blue boxes hold steps that create FRs and DPs. The orange boxes hold steps for physical entities. The two grey boxes mark the start and the end.

**What we redraw.** Slide 16 of the deck is a picture with the title "System Design & Development" and the subtitle "V-Model". It places station labels along two sloping lines. This drawing places each station in a box. It keeps the order, the three captions, and the two directions.

The slide has no more text, so we wrote the short explanations above. Refer to [V-model](v-model.md) for the method.

## Links

- depicts: [V-model](v-model.md)
