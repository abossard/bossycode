---
id: fig-concurrent-engineering-table
type: figure
title: Table: the concurrent engineering matrix [C] = [A][B]
summary: Six combinations of [A] and [B] give six forms of [C]. Cases 1, 3, and 4 keep [C] diagonal or triangular. The other cases make [C] full.
sources: suh-ch10 s70
skills: axiomatic-review
---

The table combines product design and process design. Matrix [A] relates FRs to DPs in the [design equation](design-equation.md). Matrix [B] relates DPs to PVs in the [process design equation](process-design-equation.md). Their product [C], the [concurrent engineering matrix](concurrent-engineering-matrix.md), relates FRs directly to PVs.

Each row shows the forms of [A] and [B] and the form of their product [C].

| Case | [A] | [B] | [C] = [A][B] |
|------|-----|-----|--------------|
| 1 | diagonal | diagonal | diagonal |
| 2 | diagonal | full | full |
| 3 | diagonal | lower triangular | lower triangular |
| 4 | lower triangular | lower triangular | lower triangular |
| 5 | lower triangular | upper triangular | full |
| 6 | full | full | full |

A diagonal [C] is uncoupled, a triangular [C] is decoupled, and a full [C] is coupled. Designers can work on the product and process at the same time only in cases 1, 3, and 4.

In case 5, [A] is lower triangular and [B] is upper triangular. Each satisfies the [Independence Axiom](independence-axiom.md) on its own, but their product is full. The product and process designs pass separately but fail together.

**What is redrawn.** The table comes from Table 1.3 on slide 70, "Requirements for Concurrent Engineering". It uses words in place of the deck symbols: a backslash for diagonal, LT and UT for triangular, and X for full. The slide gives only the table and title. The explanation of the six cases is our reading.

**Deck erratum.** The deck prints the last column heading as "[C] = [A] {B]". The correct form is [C] = [A][B].

## Links

- depicts: [concurrent engineering matrix](concurrent-engineering-matrix.md), [design equation](design-equation.md), [process design equation](process-design-equation.md)
