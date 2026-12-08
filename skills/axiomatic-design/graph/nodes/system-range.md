---
id: system-range
type: concept
title: System range
summary: The system range is the set of values that a design gives for an FR. A probability density function shows that set.
sources: suh-ch10 s15 s18 s19 s74 s75 s77
skills: axiomatic-select
---

Slide 18 links the system range to the DPs: "To satisfy the FR, we have to map FRs in the physical domain and identify DPs." Its plot adds a curve labelled "System range" next to the [design range](design-range.md) band. After the designer selects the DPs, the design gives an FR a spread of values. That spread is the system range.

Slide 75 calls it the range "that the proposed design can provide to satisfy the FR". Slide 15 draws it as a probability density function f(FR) with the width |sr|.

The plots of slides 19 and 74 mark two properties of the curve:

- Its peak can lie away from the target. The distance is the bias.
- It has a spread, labelled "variation from the peak value". The caption of slide 74 adds that "the deviation from the mean is equal to the square root of the variance."

The graph covers the two properties in [bias and variance](bias-and-variance.md).

The area under the curve, Asr, is 1.0 "in most cases (since the total area of the probability distribution function is equal to the total probability, which is one)" (slide 75).

The part inside the design range is the [common range](common-range.md). Its share of the whole gives the probability that the design meets the FR. That probability sets the [information content](information-content.md).

In [buying a house](ex-buying-a-house.md), each town has a system range for every FR. Town A, for example, has a commuting time from 20 to 40 minutes (slide 77). The deck lets the reader assume a uniform distribution inside each system range.

The graph draws the three ranges in [the ranges figure](fig-ranges.md).

## Links

- contrasts-with: [design range](design-range.md)
- requires: [design parameter](design-parameter.md)
