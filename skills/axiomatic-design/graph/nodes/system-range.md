---
id: system-range
type: concept
title: System range
summary: The system range is the set of values that a design gives for an FR. A probability density function shows that set.
sources: suh-ch10 s15 s18 s19 s74 s75 s77
skills: axiomatic-select
---

Slide 18 links the system range to the DPs: "To satisfy the FR, we have to map FRs in the physical domain and identify DPs." Its plot adds a curve labelled "System range" next to the [design range](design-range.md). The system range is the spread of possible FR values once you select the DPs.

Slide 75 calls it the range "that the proposed design can provide to satisfy the FR". Slide 15 draws it as a probability density function f(FR) with the width |sr|.

The plots on slides 19 and 74 mark two properties:

- Bias is the distance from the target to the peak.
- It has a spread, labelled "variation from the peak value". The caption of slide 74 adds that "the deviation from the mean is equal to the square root of the variance."

Refer to [bias and variance](bias-and-variance.md) for the two properties.

The area under the curve, Asr, is 1.0 "in most cases (since the total area of the probability distribution function is equal to the total probability, which is one)" (slide 75).

The part inside the design range is the [common range](common-range.md). Its share of the total area is the probability that the design meets the FR. Use that probability to find the [information content](information-content.md).

In [buying a house](ex-buying-a-house.md), each town has a system range for each FR. Town A has a commute of 20 to 40 minutes (slide 77). You can assume a uniform distribution within each system range.

[The ranges figure](fig-ranges.md) shows all three ranges.

## Links

- contrasts-with: [design range](design-range.md)
- requires: [design parameter](design-parameter.md)
