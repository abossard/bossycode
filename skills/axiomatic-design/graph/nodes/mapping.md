---
id: mapping
type: method
title: Mapping
summary: A mapping moves from one domain to the next. For each what on the left, the designer selects a how on the right. The middle and last mappings use matrix equations.
sources: suh-ch10 s3 s10 s13 s14 s17 s18; homay-2026 p3 p4
---

Slide 3 draws an arrow labelled "Mapping" between adjacent [domains](four-domains.md): customer to functional, functional to physical, and physical to process. Slide 14 shows the middle arrow alone. It maps {FR} in the functional domain to {DP} in the physical domain.

Slide 18 gives the need for mapping: "To satisfy the FR, we have to map FRs in the physical domain and identify DPs." The plot on slide 17 shows only the FR [design range](design-range.md). Slide 18 adds the [system range](system-range.md) after the designer selects the DPs. Only then can the designer compare the ranges.

The paper gives each of the three steps its own name in its Figure 1 (page 3):

| From | To | Name in the paper |
|------|----|-------------------|
| CAs | FRs | mapping (translation) |
| FRs | DPs | decomposition (zigzagging) |
| DPs | PVs | mapping (transformation) |

Two of the mappings have an equation:

```
{FRs} = [A] {DPs}     the design equation (slide 10)
{DPs} = [B] {PVs}     the process design equation (slide 13)
```

Refer to [design equation](design-equation.md) and [process design equation](process-design-equation.md).

The first mapping has no equation. The paper says that the axioms and design equations apply only after the top FRs come out. They do not tell the designer how to write the top FRs from business needs (page 4). Refer to [problem formulation](problem-formulation.md) for that first step.

The designer does not make the middle mapping only once. Refer to [zigzagging](zigzagging.md) for that mapping at each hierarchy level.

## Links

- part-of: [design](design.md)
- judged-by: [design matrix](design-matrix.md)
- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
