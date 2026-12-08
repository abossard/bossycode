---
id: fig-ranges
type: figure
title: Figure: design range, system range and common range
summary: A band marks the permitted values of one FR. A density curve shows the design output. The curve area inside the band is the common range.
sources: suh-ch10 s17-s19 s73-s75
skills: axiomatic-select
---

![A density curve of the system range, a band for the design range, and the shaded common range where they overlap](../../visuals/ranges.svg)

The horizontal axis shows the value of one FR. The vertical axis shows probability density.

- The blue band shows the [design range](design-range.md), which holds the permitted FR values. The target sits in the middle of the band.
- The orange curve shows the [system range](system-range.md), which gives the frequency of each value from the selected design.
- The hatched area under the curve and inside the band shows the [common range](common-range.md). Its share of the total area gives the probability that the design meets the FR.

Two arrows name the two ways that a design misses. The bias equals the distance from the target to the curve peak. The variation equals the spread around the peak. The deck takes this spread as the square root of the variance. The common range grows when the bias or the variation gets smaller. Refer to [bias and variance](bias-and-variance.md).

The right box gives formulas that turn the picture into a number. P equals the common range area divided by the system range area. The [information content](information-content.md) equals log2(1 / P) in bits. A density curve has an area of 1, so P equals the common range area.

**What we redraw.** The deck starts the picture with the design range on slide 17. Slide 18 adds the system range, and slide 19 adds the target, bias, common range, and variation. Slide 74 shows the full figure again. This drawing uses the full figure.

The brackets under the axis help a reader tell the two ranges apart without colour.

Slides 73 and 75 give the formulas in the box. The deck caption says that the common range calculation treats the design range as a uniform distribution.

## Links

- depicts: [design range](design-range.md), [system range](system-range.md), [common range](common-range.md), [bias and variance](bias-and-variance.md), [information content](information-content.md)
