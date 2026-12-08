---
id: ex-refrigerator
type: example
title: Example: refrigerator design
summary: The freeze and chill FRs map to two sections without coupling. At the next level, each section becomes decoupled when its fan comes first.
sources: suh-ch10 s59-s68
skills: axiomatic-decompose
---

The deck uses this case to show [zigzagging](zigzagging.md) and the [design matrix](design-matrix.md) at two levels. It follows Example 1.7 of Suh 2001.

**Level 1 (slides 59, 60).** FR1 freezes food for long-term preservation. FR2 keeps food cold for short-term preservation. DP1 is the freezer section, and DP2 is the chiller section. The design is [uncoupled](uncoupled-design.md).

|     | DP1 | DP2 |
|-----|-----|-----|
| FR1 | X | 0 |
| FR2 | 0 | X |

**Level 2, freezer (slides 61, 62, 66).** "Having chosen the DP1", the deck decomposes FR1 and selects one DP for each derived FR.

- FR11 controls the freezer temperature within -18 C plus or minus 2 C. DP11 uses a sensor and compressor system. The system switches the compressor on and off around the set temperature.
- FR12 keeps the temperature uniform through the freezer section. DP12 is a system for air circulation. The system blows air through the section at all times.
- FR13 controls the humidity to 50 % relative humidity. DP13 is a condenser that condenses moisture from the returned air.

With the order FR12, FR11, FR13, the matrix has a triangle. The deck calls the design [decoupled](decoupled-design.md). The fan, DP12, changes all three FRs, so it comes first in the [DP sequence](dp-sequence.md).

|      | DP12 | DP11 | DP13 |
|------|------|------|------|
| FR12 | X | 0 | 0 |
| FR11 | X | X | 0 |
| FR13 | X | 0 | X |

**Level 2, chiller (slides 63, 64, 66).** FR21 controls the chiller temperature from 2 to 3 C with a sensor and compressor system, DP21. FR22 keeps the temperature within 1 C of a preset value with a system for air circulation, DP22. The matrix again has a triangle, and the fan comes first.

|      | DP22 | DP21 |
|------|------|------|
| FR22 | X | 0 |
| FR21 | X | X |

**Full matrix (slide 67).** The two blocks do not touch each other, and each block is triangular.

|      | DP12 | DP11 | DP13 | DP22 | DP21 |
|------|------|------|------|------|------|
| FR12 | X | 0 | 0 | 0 | 0 |
| FR11 | X | X | 0 | 0 | 0 |
| FR13 | X | 0 | X | 0 | 0 |
| FR22 | 0 | 0 | 0 | X | 0 |
| FR21 | 0 | 0 | 0 | X | X |

**Second matrix (slide 68).** The deck shows a variant without comment. Row FR22 now has its only X under DP12, the freezer fan. FR12 and FR22 then use the same DP and cannot stay independent. This case matches [Theorem 1](theorem-1-insufficient-dps.md); that conclusion states our reading. The deck prints "0/X" in the last cell, shown here as X.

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
