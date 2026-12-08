---
id: common-range
type: concept
title: Common range
summary: The common range is the part of the system range inside the design range. Its ratio to the system range gives the probability that the design meets the FR.
sources: suh-ch10 s15 s19 s74 s75 s80
skills: axiomatic-select
---

Slides 19 and 74 mark the region where the [system range](system-range.md) curve lies inside the [design range](design-range.md). The slides label the region "Area of Common Range (Ac)". Slide 75 writes the area as Acr.

The ratio of the common range to the system range gives the probability of success. Let Asr name the area under the full system range:

```
P = Acr / Asr
I = log2(Asr / Acr)        (1.9)
```

The second line gives the [information content](information-content.md) as slide 75 states it. In most cases, Asr equals 1.0, so P equals Acr.

Three cases cover every design:

| System range | Common range | P | I |
|--------------|--------------|---|---|
| lies entirely inside the design range | all of it | 1 | 0 |
| lies partly inside | a part | between 0 and 1 | above 0 |
| lies entirely outside | none | 0 | infinite |

Town A in [buying a house](ex-buying-a-house.md) shows the last case: "the design range and the system range do not overlap at all" (slide 80).

When the system range is uniform, the areas become widths. In the same example, town A gives a commute time of 20 to 40 minutes. Its design range runs from 15 to 30 minutes. The overlap is 10 minutes of 20, so P equals 0.5.

The deck states one assumption: "The design range is assumed to have a uniform probability distribution in determining the common range." (slide 74)

A designer increases the common range by moving the system range toward the target or by reducing its spread. Refer to [bias and variance](bias-and-variance.md).

![Design range, system range and common range on one density plot](../../visuals/ranges.svg)

## Links

- requires: [design range](design-range.md), [system range](system-range.md)
- leads-to: [information content](information-content.md)
