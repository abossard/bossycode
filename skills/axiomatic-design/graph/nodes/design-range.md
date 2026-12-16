---
id: design-range
type: concept
title: Design range
summary: A design range is the band of values in which an FR counts as met. The designer sets the band as part of the requirement before selecting a solution.
sources: suh-ch10 s15 s17 s19 s61 s74 s75; homay-2026 p4 p9 p10
skills: axiomatic-formulate axiomatic-select
---

Slide 17 states the rule: "FR must be satisfied within the design range." The horizontal axis shows the FR value. The vertical axis shows probability density. Two vertical lines mark the design range. Slide 15 shows the lower and upper limits and the width |dr|.

The design range is the tolerance that the designer sets for an FR, independent of the solution. Slide 75 calls this "specifying the Design Range (dr) for the FR".

The paper says that [problem formulation](problem-formulation.md) "is completed when the design range for the FRs, along with the relevant constraints, has been defined" (page 4). The example on [tank level](ex-tank-level.md) uses a range from 10 ms to 50 ms (page 10). Refer to [acceptance of essential FRs](fr-acceptance.md).

Two details from the deck's plots:

- The target lies within the design range (slide 19). The [bias](bias-and-variance.md) is the distance from the target to the mean of the system range.
- To calculate the overlap, "the design range is assumed to have a uniform probability distribution" (slide 74). All values within the range count equally.

Compare the design range with the [system range](system-range.md) of the selected design. The overlap is the [common range](common-range.md). Use it to calculate [information content](information-content.md). [The ranges figure](fig-ranges.md) shows all three.

Examples from the deck:

| FR | Design range |
|----|--------------|
| Freezer temperature (slide 61) | -18 C plus or minus 2 C |
| Commuting time in [buying a house](ex-buying-a-house.md) | 15 to 30 minutes |

For the software view, refer to [information content in software](sw-information-content.md).

## Links

- part-of: [functional requirement](functional-requirement.md)
- contrasts-with: [system range](system-range.md)
