---
id: fig-house-ranges
type: figure
title: Figure: three towns against four design ranges
summary: Each house FR has a design-range band and system-range bars for towns A, B, and C. The figure gives each information content in bits.
sources: suh-ch10 s76-s80
skills: axiomatic-select
---

![Four rows, one per FR, each with a design range band and three bars for towns A, B and C](../../visuals/house-ranges.svg)

The figure shows the full [house example](ex-buying-a-house.md) at once. It gives each FR one row and gives that row its own scale.

- The blue band is the [design range](design-range.md) of that FR. If the range has no upper or lower end, the band reaches the scale edge. A small arrow says "and above" or "and below".
- Each bar is the [system range](system-range.md) of one town. The deck assumes a uniform distribution inside a system range, so the drawing uses a bar instead of a curve.
- The green part of a bar lies inside the band. It is the [common range](common-range.md). The orange part lies outside.
- The number on the right is the [information content](information-content.md) for that town and that FR. It equals log2 of the whole bar length divided by the green length.

Look at three results. Town B's commute lies wholly inside the band, so it needs 0 bits.

The bar for town B's school spans 25 points. 10 points lie inside. This gives log2(25 / 10) = 1.32 bits. Town A's air bar does not touch the band. The probability is zero, and the information content is infinite.

The last line adds the rows. Town A cannot qualify because one infinite term makes the sum infinite. Town B needs 1.32 bits, and town C needs 5.0 bits. Town B is the best choice.

**What is redrawn.** The deck draws two of the twelve cases as density plots: commuting time on slide 78 and school quality on slide 79. This drawing applies the same idea to all twelve cases. It uses data from slides 76 and 77 and results from slide 80.

The drawing uses bars instead of flat density curves. Town C's air quality reads "350 and up" in the deck. The bar ends at 365 because a year has no more days.

## Links

- depicts: [buying a house](ex-buying-a-house.md), [information content](information-content.md), [common range](common-range.md), [design range](design-range.md), [system range](system-range.md)
