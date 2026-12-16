---
id: concurrent-engineering-matrix
type: concept
title: Concurrent engineering matrix
summary: The product [C] = [A][B] links functional requirements to process variables. A diagonal or triangular result keeps the requirements independent through the process.
sources: suh-ch10 s10 s13 s70
---

The [design equation](design-equation.md) relates FRs to DPs through [A]. The [process design equation](process-design-equation.md) relates DPs to PVs through [B]. Substitute the second equation into the first to relate FRs directly to process variables:

```
{FRs} = [A] {DPs} = [A][B] {PVs} = [C] {PVs}
```

Slide 70, "Requirements for Concurrent Engineering", gives Table 1.3. The title calls it "the characteristic of concurrent engineering matrix [C]" for six pairs of [A] and [B]:

| Case | [A] | [B] | [C] = [A][B] |
|------|-----|-----|--------------|
| 1 | diagonal | diagonal | diagonal |
| 2 | diagonal | full | full |
| 3 | diagonal | lower triangular | lower triangular |
| 4 | lower triangular | lower triangular | lower triangular |
| 5 | lower triangular | upper triangular | full |
| 6 | full | full | full |

The deck does not explain the table. The [three forms of the matrix](design-matrix.md) give this reading:

- Only cases 1, 3 and 4 keep the FRs independent through the process. In those cases, [C] is diagonal or triangular.
- In case 2, the coupled process makes the result coupled even though the product design is uncoupled.
- In case 5, two decoupled designs give a coupled result. One matrix is lower triangular and the other is upper triangular. Their product is full.

Judge the product design and the process design together. This is the requirement in the slide title.

[The figure node](fig-concurrent-engineering-table.md) shows the same table in the deck's notation.

**Deck erratum.** The deck prints "[C] = [A] {B]" in the table header. Read [C] = [A][B]. The slide does not show the chained equation above. The equation follows from slides 10 and 13.

## Links

- requires: [design equation](design-equation.md), [process design equation](process-design-equation.md)
- judged-by: [design matrix](design-matrix.md)
