---
id: concurrent-engineering-matrix
type: concept
title: Concurrent engineering matrix
summary: The product [C] = [A][B] links functional requirements to process variables. A diagonal or triangular result keeps the requirements independent through the process.
sources: suh-ch10 s10 s13 s70
---

The [design equation](design-equation.md) links FRs to DPs through [A]. The [process design equation](process-design-equation.md) links DPs to PVs through [B]. Put the second equation into the first to link FRs directly to process variables:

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

The deck gives the table and no comment. Read with the [three forms of the matrix](design-matrix.md), it says the following:

- The FRs stay independent through the process only in cases 1, 3 and 4. In these cases, [C] is diagonal or triangular.
- A good product design does not suffice by itself. Case 2 has an uncoupled product design, but the coupled process design makes the result coupled.
- Two decoupled designs can make a coupled result. Case 5 has triangles that point in opposite directions, and their product is full.

The designer must judge the product design and the process design together. This rule matches the slide title.

The same table, redrawn in the deck's own notation, is in [its figure node](fig-concurrent-engineering-table.md).

**Deck erratum.** The table header prints "[C] = [A] {B]". Read [C] = [A][B]. The slide does not print the chained equation above. The equation follows from slides 10 and 13.

## Links

- requires: [design equation](design-equation.md), [process design equation](process-design-equation.md)
- judged-by: [design matrix](design-matrix.md)
