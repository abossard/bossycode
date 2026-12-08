---
id: bias-and-variance
type: concept
title: Bias and variance
summary: Bias and variance show two ways a system range misses its design range. Bias shifts its peak from the target. Variance makes it too wide.
sources: suh-ch10 s19 s21 s74 s81
skills: axiomatic-select
---

The plots on slides 19 and 74 mark bias and variance on the [system range](system-range.md) curve.

- Bias. The plot labels one line "Target" inside the [design range](design-range.md). It places a second line at the peak of the system range. It labels the horizontal distance between the lines "Bias".
- Variance. The plot labels the curve spread "Variation from the peak value". The caption of slide 74 adds that "the deviation from the mean is equal to the square root of the variance."

Bias and variance make the [common range](common-range.md) smaller. Bias shifts the curve out of the design range. Variance spreads the curve past the band edges. A smaller common range gives a lower probability of success and a higher [information content](information-content.md).

Slide 81 gives the two remedies in the fourth of the [common mistakes](common-mistakes.md). A robust design minimizes information content "through elimination of bias and reduction of variance". The words call for removal of bias and reduction of variance. Refer to [robust design](robust-design.md) and [the mistake of not creating one](mistake-not-robust.md).

To remove bias, the designer changes a DP and moves the system range. Slide 21 shows a problem that can occur when the FRs are not independent. A change moves the system range of FR1 toward its design range, but the same change moves FR2 away. Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

[the ranges figure](fig-ranges.md) draws the three ranges, the target, the bias and the variation together.

## Links

- part-of: [system range](system-range.md)
- leads-to: [information content](information-content.md)
- requires: [design range](design-range.md)
