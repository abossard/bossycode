---
id: ex-buying-a-house
type: example
title: Example: buying a house
summary: A family compares three towns against four FRs. Town B needs 1.32 bits, town C needs 5.0 bits, and town A cannot meet one FR.
sources: suh-ch10 s76-s80
skills: axiomatic-select
---

The deck uses the [Information Axiom](information-axiom.md) to compare towns for the Wade family. The family has four FRs, each with a [design range](design-range.md):

| FR | Design range |
|----|--------------|
| FR1 Commuting time | 15 to 30 minutes |
| FR2 Quality of the high school | more than 65 % of graduates go to reputable colleges |
| FR3 Quality of air | good on more than 340 days a year |
| FR4 Price of a four bedroom house with 3,000 square feet | less than $650,000 |

Each town offers a [system range](system-range.md) for each FR:

| Town | Commute (min) | School (%) | Air (days) | Price ($) |
|------|---------------|------------|------------|-----------|
| A | 20 to 40 | 50 to 70 | 300 to 320 | 450k to 550k |
| B | 20 to 30 | 50 to 75 | 340 to 350 | 450k to 650k |
| C | 25 to 45 | 50 to 80 | 350 and up | 600k to 800k |

The deck assumes a uniform distribution within each system range. To find the probability P of meeting an FR, divide the width of the [common range](common-range.md) by the width of the system range. The [information content](information-content.md) equals log2(1 / P).

For town A, the commute range is 20 minutes wide. The overlap covers 10 minutes, from 20 to 30, so P = 0.5 and I = 1.0 bit. For town B, 10 of the 25 percentage points in the school range lie above 65 %. Thus, P = 0.4 and I = 1.32 bits.

| Town | I1 | I2 | I3 | I4 | Total (bits) |
|------|----|----|----|----|--------------|
| A | 1.0 | 2.0 | infinite | 0 | infinite |
| B | 0 | 1.32 | 0 | 0 | 1.32 |
| C | 2.0 | 1.0 | 0 | 2.0 | 5.0 |

For air quality in town A, the system range does not overlap the design range. The probability is zero, so the information content is infinite. Good values for the other FRs cannot offset that result. Town B has the lowest information content, so it is the best choice.

Use the same table as the tool input: `python3 ../../tools/adx.py info ../../examples/select-house.md`.

![Ranges of the three towns against the four design ranges](../../visuals/house-ranges.svg)

## Links

- illustrates: [Information Axiom](information-axiom.md), [information content](information-content.md), [common range](common-range.md)
- requires: [design range](design-range.md), [system range](system-range.md)
