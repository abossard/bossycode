---
id: design-range
type: concept
title: Design range
summary: A design range is the band of values in which an FR counts as met. The designer sets the band as part of the requirement before selecting a solution.
sources: suh-ch10 s15 s17 s19 s61 s74 s75; homay-2026 p4 p9 p10
skills: axiomatic-formulate axiomatic-select
---

Slide 17 states the rule: "FR must be satisfied within the design range." The plot puts the FR value on the horizontal axis and the probability density on the vertical axis. The design range lies between two vertical lines. Slide 15 names the lower and upper bounds and the width |dr|.

The design range is the tolerance that the designer sets. Slide 75 calls this work "specifying the Design Range (dr) for the FR". The range belongs to the requirement. No design solution sets its bounds.

The paper makes the range a condition for a finished [problem formulation](problem-formulation.md). The step "is completed when the design range for the FRs, along with the relevant constraints, has been defined" (page 4). The [tank level example](ex-tank-level.md) uses a range from 10 ms to 50 ms (page 10). Refer to [acceptance of essential FRs](fr-acceptance.md).

Two details from the deck's plots:

- A target lies inside the design range (slide 19). The distance from the target to the mean of the system range is the [bias](bias-and-variance.md).
- To calculate the overlap, "the design range is assumed to have a uniform probability distribution" (slide 74). Each value inside the band counts as equally good.

The designer compares the design range with the [system range](system-range.md). The selected design gives the system range. The overlap gives the [common range](common-range.md), and the common range supports the [information content](information-content.md) calculation. [the ranges figure](fig-ranges.md) draws all three ranges together.

Examples from the deck:

| FR | Design range |
|----|--------------|
| Freezer temperature (slide 61) | -18 C plus or minus 2 C |
| Commuting time in [buying a house](ex-buying-a-house.md) | 15 to 30 minutes |

For the software view, refer to [information content in software](sw-information-content.md).

## Links

- part-of: [functional requirement](functional-requirement.md)
- contrasts-with: [system range](system-range.md)
