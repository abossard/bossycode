---
id: fig-house-ranges
type: figure
title: Figure: three towns against four design ranges
summary: Each house FR has a design-range band and system-range bars for towns A, B, and C. The figure gives each information content in bits.
sources: suh-ch10 s76-s80
skills: axiomatic-select
---

![Four rows, one per FR, each with a design range band and three bars for towns A, B and C](../../visuals/house-ranges.svg)

The figure shows the full [house example](ex-buying-a-house.md). Each FR has its own row and scale.

- The blue band marks the [design range](design-range.md) for that FR. If the range has no upper or lower limit, the band extends to the edge of the scale. A small arrow marks "and above" or "and below".
- Each bar shows the [system range](system-range.md) of one town. The deck assumes a uniform distribution within that range, so the drawing uses a bar instead of a curve.
- The green part of the bar lies inside the band and shows the [common range](common-range.md). The orange part lies outside the band.
- The number on the right is the [information content](information-content.md) for that town and FR. Divide the full bar length by the length of the green part, then take log2 of the result.

Town B's commute range lies entirely inside the band, so its information content is 0 bits.

For town B's school, 10 of the 25 points lie inside the band. This gives log2(25 / 10) = 1.32 bits. For air quality in town A, the bar does not overlap the band. The probability is zero, so the information content is infinite.

The last line shows the sum for each town. Town A cannot qualify because one infinite term makes the sum infinite. Town B has 1.32 bits and town C has 5.0 bits. Town B is the best choice.

**What is redrawn.** The deck shows density plots for two of the twelve cases: commuting time on slide 78 and school quality on slide 79. This drawing shows all twelve cases, with data from slides 76 and 77 and results from slide 80.

The drawing uses bars instead of flat density curves. The deck shows town C's air quality as "350 and up". The bar stops at 365 days, the upper limit for a year in this example.

## Links

- depicts: [buying a house](ex-buying-a-house.md), [information content](information-content.md), [common range](common-range.md), [design range](design-range.md), [system range](system-range.md)
