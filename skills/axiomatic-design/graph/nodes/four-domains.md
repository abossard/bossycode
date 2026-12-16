---
id: four-domains
type: concept
title: Four domains of the design world
summary: The customer, functional, physical, and process domains hold CAs, FRs, DPs, and PVs. Each pair of adjacent domains maps what to how.
sources: suh-ch10 s3 s4; homay-2026 p3
skills: axiomatic-design axiomatic-formulate
---

Slide 3 divides design into four domains. Braces mark the characteristic vector for each domain.

| Domain | Vector | Holds |
|--------|--------|-------|
| Customer | {CAs} | the [customer attributes](customer-attribute.md): what the customer wants |
| Functional | {FRs} | the [functional requirements](functional-requirement.md): what the design must do |
| Physical | {DPs} | the [design parameters](design-parameter.md): how the design does it |
| Process | {PVs} | the [process variables](process-variable.md): how the DPs are produced |

A [mapping](mapping.md) connects each domain to the next. The domain on the left states what the design must do. The domain on the right states how. The functional domain states how to meet customer needs and what the physical design must do. The paper shows these two roles below Figure 1 on page 3.

The paper calls the first domain the business domain. It names three steps (page 3): translation from CAs to FRs, decomposition by [zigzagging](zigzagging.md) between FRs and DPs, and transformation from DPs to PVs.

The domains apply in many fields. Slide 4 gives examples for manufacturing, materials, software, organizations, systems, and business. Refer to [the table](fig-domain-table.md) or [our notes on software](sw-domains.md).

![The four domains with their vectors and the three mappings](../../visuals/four-domains.svg)

## Links

- part-of: [Axiomatic Design](axiomatic-design.md)
- requires: [mapping](mapping.md)
