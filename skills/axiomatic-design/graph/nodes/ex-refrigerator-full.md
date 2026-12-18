---
id: ex-refrigerator-full
type: example
title: Example: refrigerator fans together
summary: Separate fans let you set the freezer and chiller independently. A shared fan changes the two sections.
sources: suh-ch10 s67-s68
skills: axiomatic-decompose
---

## With separate fans

Changes in one section leave the other section alone (slide 67). Set each fan before the other parts in its section.

| Need | Freezer fan | Freezer compressor and sensor | Condenser | Chiller fan | Chiller compressor and sensor |
|------|-------------|-------------------------------|-----------|-------------|-------------------------------|
| Cool the freezer evenly | X | 0 | 0 | 0 | 0 |
| Keep the freezer at -18 C, plus or minus 2 C | X | X | 0 | 0 | 0 |
| Keep relative humidity at 50 % | X | 0 | X | 0 | 0 |
| Stay within 1 C of the preset temperature | 0 | 0 | 0 | X | 0 |
| Keep the chiller at 2 to 3 C | 0 | 0 | 0 | X | X |

## With a shared fan

Slide 68 shows the freezer fan doing the work of two fans. You cannot set the two needs independently. The slide does not say why.

| Need | Freezer fan | Freezer compressor and sensor | Condenser | Chiller fan | Chiller compressor and sensor |
|------|-------------|-------------------------------|-----------|-------------|-------------------------------|
| Cool the freezer evenly | X | 0 | 0 | 0 | 0 |
| Keep the freezer at -18 C, plus or minus 2 C | X | X | 0 | 0 | 0 |
| Keep relative humidity at 50 % | X | 0 | X | 0 | 0 |
| Stay within 1 C of the preset temperature | X | 0 | 0 | 0 | 0 |
| Keep the chiller at 2 to 3 C | 0 | 0 | 0 | X | X |

The last cell uses `X` for the slide's `0/X`. For the labels on the slides, open Source notation in [the refrigerator example](ex-refrigerator.md).

## Links

- part-of: [refrigerator example](ex-refrigerator.md)
- illustrates: [decoupled design](decoupled-design.md), [coupled design](coupled-design.md)
