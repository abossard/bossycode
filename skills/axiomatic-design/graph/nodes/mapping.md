---
id: mapping
type: method
title: Mapping
summary: A mapping moves from one domain to the next. For each what on the left, the designer selects a how on the right. The middle and last mappings use matrix equations.
sources: suh-ch10 s3 s10 s13 s14 s17 s18; homay-2026 p3 p4
---

Slide 3 labels the arrows between adjacent [domains](four-domains.md) "Mapping": customer to functional, functional to physical, and physical to process. Slide 14 isolates the middle arrow, from {FR} in the functional domain to {DP} in the physical domain.

Slide 18 gives the reason for mapping: "To satisfy the FR, we have to map FRs in the physical domain and identify DPs." Slide 17 shows only the FR [design range](design-range.md). After you select the DPs, you can plot the [system range](system-range.md), as on slide 18, and compare the two ranges.

Figure 1 in the paper names the three steps (page 3):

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

The first mapping has no equation. The axioms and equations apply only after you write the top FRs. They do not tell you how to get those FRs from business needs (page 4). Refer to [problem formulation](problem-formulation.md) for that step.

Do the middle mapping at each level of the hierarchy. Refer to [zigzagging](zigzagging.md) for the method.

## Links

- part-of: [design](design.md)
- judged-by: [design matrix](design-matrix.md)
- requires: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
