---
id: fig-four-domains
type: figure
title: Figure: the four domains
summary: Four domains run from left to right. Three mappings connect the customer, functional, physical, and process domains, and each pair has a what and a how.
sources: suh-ch10 s3; homay-2026 p3
skills: axiomatic-design axiomatic-formulate
---

![Four domains in a row, each holding its vector, with a mapping arrow between each neighbouring pair](../../visuals/four-domains.svg)

Read from left to right. Each rounded box shows one of the [four domains](four-domains.md) and its vector. The vectors are [customer attributes](customer-attribute.md) {CA}, [functional requirements](functional-requirement.md) {FR}, [design parameters](design-parameter.md) {DP}, and [process variables](process-variable.md) {PV}.

Each arrow shows a [mapping](mapping.md). The paper calls the first translation from needs to FRs. The second is decomposition by zigzagging between FRs and DPs. The third is transformation from DPs to PVs. The middle arrow points both ways because [zigzagging](zigzagging.md) alternates between two domains.

The two bottom rows show how the meaning of what and how depends on the pair. The left domain states what to achieve. The right domain states how to achieve it. The functional domain gives the how for the customer domain and the what for the physical domain.

**What is redrawn.** The four boxes, vectors, and three "mapping" arrows come from slide 3, after Figure 1.2 in Suh 2001. Figure 1 of the paper (page 3) gives the mapping names and the what and how rows.

The paper calls the first domain the business domain. The drawing uses the deck's name and notes the other name. We added the colours. In every graph drawing, blue marks the functional side and orange marks the physical side.

## Links

- depicts: [four domains](four-domains.md), [mapping](mapping.md), [customer attribute](customer-attribute.md), [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [process variable](process-variable.md)
