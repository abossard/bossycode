---
id: bias-and-variance
type: concept
title: Bias and variance
summary: Bias and variance show two ways a system range misses its design range. Bias shifts its peak from the target. Variance makes it too wide.
sources: suh-ch10 s19 s21 s74 s81
skills: axiomatic-select
---

The plots on slides 19 and 74 mark bias and variance on the curve for the [system range](system-range.md).

- Bias. The plot shows a line marked "Target" inside the [design range](design-range.md) and a second line at the peak of the system range. It labels the horizontal distance between them "Bias".
- Variance. The plot labels the spread of the curve "Variation from the peak value". The caption on slide 74 adds that "the deviation from the mean is equal to the square root of the variance."

Bias shifts the curve away from the target. Variance spreads it past the limits of the design range. Both can reduce the [common range](common-range.md). A smaller common range reduces the probability of success and increases [information content](information-content.md).

Slide 81 gives two remedies in the fourth of the [common mistakes](common-mistakes.md). A robust design minimizes information content "through elimination of bias and reduction of variance". Refer to [robust design](robust-design.md) and [the mistake of not creating one](mistake-not-robust.md).

To remove bias, change a DP to shift the system range. Slide 21 shows the risk if the FRs are not independent. One change moves the system range for FR1 toward its design range but moves the system range for FR2 away. Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

[The ranges figure](fig-ranges.md) shows the three ranges, the target, the bias and the variation.

## Links

- part-of: [system range](system-range.md)
- leads-to: [information content](information-content.md)
- requires: [design range](design-range.md)
