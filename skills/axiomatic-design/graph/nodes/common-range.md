---
id: common-range
type: concept
title: Common range
summary: The common range is the part of the system range inside the design range. Its ratio to the system range gives the probability that the design meets the FR.
sources: suh-ch10 s15 s19 s74 s75 s80
skills: axiomatic-select
---

Slides 19 and 74 show the curve for the [system range](system-range.md). They label the area under the curve within the [design range](design-range.md) "Area of Common Range (Ac)". Slide 75 uses Acr for this area.

To find the probability of success, divide the area of the common range by Asr, the area under the full system range:

```
P = Acr / Asr
I = log2(Asr / Acr)        (1.9)
```

The second line gives the [information content](information-content.md) from slide 75. In most cases, Asr equals 1.0, so P equals Acr.

Three cases cover every design:

| System range | Common range | P | I |
|--------------|--------------|---|---|
| lies entirely inside the design range | all of it | 1 | 0 |
| lies partly inside | a part | between 0 and 1 | above 0 |
| lies entirely outside | none | 0 | infinite |

The [house example](ex-buying-a-house.md) shows the last case for air quality in town A: "the design range and the system range do not overlap at all" (slide 80).

When the system range is uniform, use widths instead of areas in the ratio. In the same example, the commute from town A takes 20 to 40 minutes. The design range is 15 to 30 minutes. The ranges overlap for 10 of the 20 minutes in the system range, so P equals 0.5.

The deck states one assumption: "The design range is assumed to have a uniform probability distribution in determining the common range." (slide 74)

A designer increases the common range by moving the system range toward the target or by reducing its spread. Refer to [bias and variance](bias-and-variance.md).

![Design range, system range and common range on one density plot](../../visuals/ranges.svg)

## Links

- requires: [design range](design-range.md), [system range](system-range.md)
- leads-to: [information content](information-content.md)
