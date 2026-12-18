---
id: ex-refrigerator
type: example
title: Example: refrigerator design
summary: The freezer and chiller have separate jobs. Inside each section, set the fan first because it changes more than one thing.
sources: suh-ch10 s59-s68
skills: axiomatic-decompose
---

## Two jobs, two sections

The freezer keeps food frozen for a long time. The chiller keeps food cold for a short time. Each section does its own job. This is an [uncoupled design](uncoupled-design.md) (slides 59 and 60).

| Need | Freezer | Chiller |
|-----|-----|-----|
| Keep food frozen | X | 0 |
| Keep food cold | 0 | X |

## Inside the freezer: set the fan first

The fan circulates air. This changes the temperature, the humidity, and how evenly the freezer cools. Set the fan first (slides 61, 62, and 66).

| Need | Freezer fan | Freezer compressor and sensor | Condenser |
|------|------|------|------|
| Cool the freezer evenly | X | 0 | 0 |
| Keep the freezer at -18 C, plus or minus 2 C | X | X | 0 |
| Keep relative humidity at 50 % | X | 0 | X |

Then set the compressor control and condenser in either order. They do not change each other's job. This is a [decoupled design](decoupled-design.md).

## Inside the chiller: set the fan first

The fan helps keep the temperature within 1 C of its preset value. The compressor and sensor keep the chiller at 2 to 3 C (slides 63, 64, and 66).

| Need | Chiller fan | Chiller compressor and sensor |
|------|------|------|------|
| Stay within 1 C of the preset temperature | X | 0 |
| Keep the chiller at 2 to 3 C | X | X |

## What if the sections share a fan?

With separate fans, changes in one section leave the other section alone (slide 67). Slide 68 shows a variant in which the freezer fan cools the chiller. The slide gives no explanation.

The fan now sets how evenly the freezer cools and how close the chiller stays to its preset temperature. You cannot set those two needs separately. This is our reading of [Theorem 1](theorem-1-insufficient-dps.md).
Compare [the two full designs](ex-refrigerator-full.md).

## Source notation

The deck follows Example 1.7 of Suh 2001. The tables below use its labels. They show [zigzagging](zigzagging.md) between the two levels.

| What the design must do | Label | Part | Label |
|-------------------------|-------|------|-------|
| Keep food frozen | FR1 | Freezer | DP1 |
| Keep food cold | FR2 | Chiller | DP2 |
| Cool the freezer evenly | FR12 | Freezer fan | DP12 |
| Keep the freezer at -18 C, plus or minus 2 C | FR11 | Freezer compressor and sensor | DP11 |
| Keep relative humidity at 50 % | FR13 | Condenser | DP13 |
| Stay within 1 C of the preset temperature | FR22 | Chiller fan | DP22 |
| Keep the chiller at 2 to 3 C | FR21 | Chiller compressor and sensor | DP21 |

**Deck erratum.** Slide 64 labels the chiller parts DP11 and DP12 and says "freezer section". Slide 67 labels the first row FR21, but the row is FR12. Slides 67 and 68 carry the title "Uncoupled", which fits only the two top-level sections. Slide 68 prints "0/X" in the last cell.

## Links

- illustrates: [zigzagging](zigzagging.md), [decoupled design](decoupled-design.md), [DP sequence](dp-sequence.md), [mistake: unrecognized decoupled design](mistake-unrecognized-decoupled.md)
- requires: [design matrix](design-matrix.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
