---
id: fig-four-domains
type: figure
title: Figure: the four domains
summary: Four domains run from left to right. Three mappings connect the customer, functional, physical, and process domains, and each pair has a what and a how.
sources: suh-ch10 s3; homay-2026 p3
skills: axiomatic-design axiomatic-formulate
---

![Four domains in a row, each holding its vector, with a mapping arrow between each neighbouring pair](../../visuals/four-domains.svg)

Read the drawing from left to right. Each rounded box names one of the [four domains](four-domains.md) and holds its vector. The vectors are [customer attributes](customer-attribute.md) {CA}, [functional requirements](functional-requirement.md) {FR}, [design parameters](design-parameter.md) {DP}, and [process variables](process-variable.md) {PV}.

An arrow between two boxes shows a [mapping](mapping.md). The paper gives each mapping a name. The first is translation from needs to FRs. The second is decomposition by zigzagging between FRs and DPs. The third is transformation from DPs to PVs. The middle arrow has two heads because [zigzagging](zigzagging.md) goes back and forth.

The two bottom rows show that what and how are relative. In each adjacent pair, the left domain states what the designer wants. The right domain states how the design gets it. Thus, the functional domain is the how of the customer domain and the what of the physical domain.

**What is redrawn.** The four boxes, vectors, and three "mapping" arrows come from slide 3, after Figure 1.2 in Suh 2001. Fig. 1 of the paper (page 3) gives the mapping names and the what and how rows.

The paper calls the first domain the business domain. The drawing keeps the deck's name and notes the other name. The colours are ours. Blue marks the functional side, and orange marks the physical side in every graph drawing.

## Links

- depicts: [four domains](four-domains.md), [mapping](mapping.md), [customer attribute](customer-attribute.md), [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [process variable](process-variable.md)
