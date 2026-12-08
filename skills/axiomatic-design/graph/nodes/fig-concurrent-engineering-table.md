---
id: fig-concurrent-engineering-table
type: figure
title: Table: the concurrent engineering matrix [C] = [A][B]
summary: Six combinations of [A] and [B] give six forms of [C]. Cases 1, 3, and 4 keep [C] diagonal or triangular. The other cases make [C] full.
sources: suh-ch10 s70
skills: axiomatic-review
---

The table joins product design and process design. Matrix [A] links FRs to DPs in the [design equation](design-equation.md). Matrix [B] links DPs to PVs in the [process design equation](process-design-equation.md). Their product [C] links FRs directly to PVs and forms the [concurrent engineering matrix](concurrent-engineering-matrix.md).

Read each row as a multiplication: the form of [A], the form of [B], and the form that [C] takes.

| Case | [A] | [B] | [C] = [A][B] |
|------|-----|-----|--------------|
| 1 | diagonal | diagonal | diagonal |
| 2 | diagonal | full | full |
| 3 | diagonal | lower triangular | lower triangular |
| 4 | lower triangular | lower triangular | lower triangular |
| 5 | lower triangular | upper triangular | full |
| 6 | full | full | full |

A diagonal [C] is uncoupled, a triangular [C] is decoupled, and a full [C] is coupled. Designers can work on the product and process at the same time only in cases 1, 3, and 4.

Case 5 gives the surprising result. Each matrix has a triangle and alone meets the [Independence Axiom](independence-axiom.md). The triangles point in opposite directions, so their product has a full form. Product design and process design can each pass alone but fail as a pair.

**What is redrawn.** The figure comes from Table 1.3 on slide 70 under the title "Requirements for Concurrent Engineering". The deck uses symbols for the forms: a backslash for diagonal, LT and UT for triangles, and X for full. The table above uses words. The text that judges the six cases states our reading. The slide gives only the table and title.

**Deck erratum.** The deck prints the last column heading as "[C] = [A] {B]". The correct form is [C] = [A][B].

## Links

- depicts: [concurrent engineering matrix](concurrent-engineering-matrix.md), [design equation](design-equation.md), [process design equation](process-design-equation.md)
