---
id: four-domains
type: concept
title: Four domains of the design world
summary: The customer, functional, physical, and process domains hold CAs, FRs, DPs, and PVs. Each pair of adjacent domains maps what to how.
sources: suh-ch10 s3 s4; homay-2026 p3
skills: axiomatic-design axiomatic-formulate
---

The deck divides the design world into four domains on slide 3. Each domain has a characteristic vector that uses braces.

| Domain | Vector | Holds |
|--------|--------|-------|
| Customer | {CAs} | the [customer attributes](customer-attribute.md): what the customer wants |
| Functional | {FRs} | the [functional requirements](functional-requirement.md): what the design must do |
| Physical | {DPs} | the [design parameters](design-parameter.md): how the design does it |
| Process | {PVs} | the [process variables](process-variable.md): how the DPs are produced |

A [mapping](mapping.md) connects each domain to the next domain. The left domain states what the design must get. The right domain states how the design gets it. The functional domain gives the how for the customer domain and the what for the physical domain. The paper shows this double role under Figure 1 on page 3.

The paper calls the first domain the business domain. It names three steps: translation from CAs to FRs, decomposition by [zigzagging](zigzagging.md) between FRs and DPs, and transformation from DPs to PVs (page 3).

The domains work in general cases. Slide 4 gives content for manufacturing, materials, software, organizations, systems, and business. Refer to [its own node](fig-domain-table.md) for the table. Refer to [the software reading](sw-domains.md) for the software row.

![The four domains with their vectors and the three mappings](../../visuals/four-domains.svg)

## Links

- part-of: [Axiomatic Design](axiomatic-design.md)
- requires: [mapping](mapping.md)
