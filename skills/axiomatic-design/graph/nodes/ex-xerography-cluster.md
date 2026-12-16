---
id: ex-xerography-cluster
type: example
title: Example: xerography machine and machine cluster
summary: Three slides show a modular machine, a two-machine cluster, and a xerography printing machine. The deck gives no FRs for them.
sources: suh-ch10 s38-s40
---

Three slides introduce system design. They show machines but give no FRs, DPs, or design matrix.

Slide 38 shows a machine from above. A robot moves along a track between two stacks of modules. One end has a loading station. The other has an unloading station. The caption "Xerography machine design" refers to Example 9.2 of Suh 2001.

Slide 39, "System integration", shows machine A beside machine B. The machines connect so that a part can pass from one to the other. The caption reads: "A cluster of two machines that are physically coupled to manufacture a part."

Slide 40 shows a printing machine that uses xerography. Light projects the original image onto an aluminum cylinder with a selenium coating. The image remains on the cylinder. A container applies toner to the charged selenium surface. A roll feeds paper to the cylinder, and a wiper roll follows.

The deck calls machines "physically coupled" when they connect. That describes the hardware. A [coupled design](coupled-design.md) describes how DPs affect FRs in a design matrix. One DP can affect more than one FR. The deck does not classify the design of the cluster.

The contents list "System design" as part of [Axiomatic Design](axiomatic-design.md). The [V-model](v-model.md) shows its steps.

## Links

- illustrates: [Axiomatic Design](axiomatic-design.md)
- contrasts-with: [coupled design](coupled-design.md)
