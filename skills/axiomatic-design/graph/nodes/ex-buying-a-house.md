---
id: ex-buying-a-house
type: example
title: Example: buying a house
summary: A family compares three towns by commute, schools, air quality, and price. Town B is most likely to meet all four needs.
sources: suh-ch10 s76-s80
skills: axiomatic-select
---

The Wade family compares three towns. First, the family sets a [range](design-range.md) for each need.

| Need | Permitted range |
|----|--------------|
| Commute | 15 to 30 minutes |
| High school | more than 65 % of graduates go to reputable colleges |
| Air quality | good on more than 340 days a year |
| Price of a four bedroom house with 3,000 square feet | less than $650,000 |

Each town offers a [range of possible results](system-range.md) for each need:

| Town | Commute (min) | School (%) | Air (days) | Price ($) |
|------|---------------|------------|------------|-----------|
| A | 20 to 40 | 50 to 70 | 300 to 320 | 450k to 550k |
| B | 20 to 30 | 50 to 75 | 340 to 350 | 450k to 650k |
| C | 25 to 45 | 50 to 80 | 350 and up | 600k to 800k |

The deck assumes a uniform distribution within each system range. To find the probability P of meeting an FR, divide the width of the [common range](common-range.md) by the width of the system range. The [information content](information-content.md) equals log2(1 / P).

For town A, the commute range is 20 minutes wide. The overlap covers 10 minutes, from 20 to 30, so P = 0.5 and I = 1.0 bit. For town B, 10 of the 25 percentage points in the school range lie above 65 %. Thus, P = 0.4 and I = 1.32 bits.

| Town | Commute | High school | Air quality | Price | Total (bits) |
|------|----|----|----|----|--------------|
| A | 1.0 | 2.0 | infinite | 0 | infinite |
| B | 0 | 1.32 | 0 | 0 | 1.32 |
| C | 2.0 | 1.0 | 0 | 2.0 | 5.0 |

Town A cannot meet the family's air quality needs. Good results for the other needs cannot make up for that. Town B has the lowest total, so it is the best choice under the [Information Axiom](information-axiom.md).

Use the same table as the tool input: `python3 ../../tools/adx.py info ../../examples/select-house.md`.

## Source notation

| Need | Requirement on the slide | Information content on the slide |
|------|--------------------------|----------------------------------|
| Commute | FR1 | I1 |
| High school | FR2 | I2 |
| Air quality | FR3 | I3 |
| Price | FR4 | I4 |

![Ranges of the three towns against the four design ranges](../../visuals/house-ranges.svg)

## Links

- illustrates: [Information Axiom](information-axiom.md), [information content](information-content.md), [common range](common-range.md)
- requires: [design range](design-range.md), [system range](system-range.md)
