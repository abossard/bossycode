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

- The blue band shows the [design range](design-range.md): the permitted FR values. The target is in the middle of the band.
- The orange curve shows the [system range](system-range.md), which gives the frequency of each value from the selected design.
- The hatched area under the curve and inside the band shows the [common range](common-range.md). Its share of the total area gives the probability that the design meets the FR.

The arrows show two ways that values can miss the target. Bias is the distance from the target to the peak. Variation is the spread around the peak. The deck uses the square root of the variance for this spread. Less bias or variation increases the common range. Refer to [bias and variance](bias-and-variance.md).

The box on the right gives the formulas. Divide the common range area by the system range area to get P. The [information content](information-content.md) equals log2(1 / P) in bits. A density curve has an area of 1, so P equals the common range area.

**What we redraw.** Slide 17 shows the design range. Slide 18 adds the system range. Slide 19 adds the target, bias, common range, and variation. Our drawing uses the full figure from slide 74.

The brackets under the axis show which range is which without colour.

Slides 73 and 75 give the formulas in the box. The deck caption says that the common range calculation treats the design range as a uniform distribution.

## Links

- depicts: [design range](design-range.md), [system range](system-range.md), [common range](common-range.md), [bias and variance](bias-and-variance.md), [information content](information-content.md)
