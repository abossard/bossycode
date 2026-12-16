---
id: ex-refrigerator
type: example
title: Example: refrigerator design
summary: The freeze and chill FRs map to two sections without coupling. At the next level, each section becomes decoupled when its fan comes first.
sources: suh-ch10 s59-s68
skills: axiomatic-decompose
---

The deck follows Example 1.7 of Suh 2001 to show [zigzagging](zigzagging.md) and the [design matrix](design-matrix.md) at two levels.

**Level 1 (slides 59, 60).** FR1 freezes food for long-term preservation. FR2 keeps food cold for short-term preservation. DP1 is the freezer section, and DP2 is the chiller section. The design is [uncoupled](uncoupled-design.md).

|     | DP1 | DP2 |
|-----|-----|-----|
| FR1 | X | 0 |
| FR2 | 0 | X |

**Level 2, freezer (slides 61, 62, 66).** "Having chosen the DP1", the deck decomposes FR1 and selects one DP for each derived FR.

- FR11 keeps the freezer at -18 C plus or minus 2 C. DP11 uses a sensor and compressor system to switch the compressor on and off around the set temperature.
- FR12 keeps the temperature uniform throughout the freezer section. DP12 circulates air through the section at all times.
- FR13 keeps relative humidity at 50 %. The condenser, DP13, removes moisture from the return air by condensation.

With FR12, FR11 and FR13 in that order, the matrix is triangular. The deck calls the design [decoupled](decoupled-design.md). The fan, DP12, affects all three FRs, so set it first in the [DP sequence](dp-sequence.md).

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X | 0 | 0 |
| FR11 | X | X | 0 |
| FR13 | X | 0 | X |

**Level 2, chiller (slides 63, 64, 66).** A sensor and compressor system, DP21, keeps the chiller temperature from 2 to 3 C for FR21. DP22 circulates air to keep the temperature within 1 C of a preset value for FR22. The matrix is triangular, so set the fan first here too.

|      | DP22 | DP21 |
|------|------|------|
| FR22 | X | 0 |
| FR21 | X | X |

**Full matrix (slide 67).** Both blocks are triangular. The entries between them are zero.

|      | DP12 | DP11 | DP13 | DP22 | DP21 |
|------|------|------|------|------|------|
| FR12 | X | 0 | 0 | 0 | 0 |
| FR11 | X | X | 0 | 0 | 0 |
| FR13 | X | 0 | X | 0 | 0 |
| FR22 | 0 | 0 | 0 | X | 0 |
| FR21 | 0 | 0 | 0 | X | X |

**Second matrix (slide 68).** The deck shows a variant but does not explain it. Row FR22 has its only X under DP12, the freezer fan. FR12 and FR22 depend on the same DP, so they cannot stay independent. We read this as a case of [Theorem 1](theorem-1-insufficient-dps.md). The deck prints "0/X" in the last cell. The table below uses X.

|      | DP12 | DP11 | DP13 | DP22 | DP21 |
|------|------|------|------|------|------|
| FR12 | X | 0 | 0 | 0 | 0 |
| FR11 | X | X | 0 | 0 | 0 |
| FR13 | X | 0 | X | 0 | 0 |
| FR22 | X | 0 | 0 | 0 | 0 |
| FR21 | 0 | 0 | 0 | X | X |

**Deck erratum.** Slide 64 labels the chiller DPs as DP11 and DP12 and says "freezer section". Slide 67 labels the first row FR21, but the row is FR12. Slides 67 and 68 carry the title "Uncoupled", which fits only the two level-1 blocks.

## Links

- illustrates: [zigzagging](zigzagging.md), [decoupled design](decoupled-design.md), [DP sequence](dp-sequence.md), [mistake: unrecognized decoupled design](mistake-unrecognized-decoupled.md)
- requires: [design matrix](design-matrix.md), [FR and DP hierarchy](fr-dp-hierarchy.md)
