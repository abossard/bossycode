---
id: fig-essential-fr-emergence
type: figure
title: Figure: how essential FRs emerge and are decomposed
summary: Step 1 maps business-domain needs to essential FRs. Steps 2, 4, and 6 map each essential FR to a DP. Steps 3, 5, and 7 return to derived FRs.
sources: homay-2026 p7
skills: axiomatic-formulate axiomatic-decompose
---

![Business domain on the left, essential FRs with their derived children in the middle, DPs on the right, and seven numbered steps](../../visuals/essential-fr-emergence.svg)

Read the drawing by its numbers.

- **Step 1** is [problem formulation](problem-formulation.md). It changes the business-domain needs into [essential FRs](essential-fr.md) FR1 through FRn. The design has no DP yet, so these FRs rest on the needs alone.
- **Steps 2, 4, and 6** map each essential FR to a DP in the physical domain.
- **Steps 3, 5, and 7** return to the functional domain. The designer writes the lower-level FRs for the DP under its essential FR. These are [derived FRs](derived-fr.md).

The drawing gives essential FRs a thick solid border and derived FRs a dashed border. The border states an important difference. A selected DP creates a derived FR, and a different DP creates a different lower-level FR. No DP sets an essential FR. Thus, the arrows in step 1 point one way.

The numbers follow the paper, which completes one essential FR before it starts the next. The dots between FR2 and FRn stand for omitted essential FRs.

**What is redrawn.** The figure comes from Fig. 2 of the paper (page 7), with the same boxes and seven numbers. The drawing changes two details. Step 1 uses one branch line to the three essential FRs, while the paper uses three arrows.

We wrote the two text lines under the drawing from the paper's caption and sections 3.2 and 4. The paper names the knowledge behind each step there. The drawing in [knowledge growth](fig-knowledge-growth.md) shows that knowledge.

## Links

- depicts: [essential FR](essential-fr.md), [derived FR](derived-fr.md), [problem formulation](problem-formulation.md), [zigzagging](zigzagging.md)
