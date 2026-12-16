---
id: redundant-design
type: concept
title: Redundant design
summary: A redundant design has more DPs than FRs. It can obey or break the Independence Axiom. The deck treats excess DPs as a common mistake.
sources: suh-ch10 s56 s71 s72 s81
skills: axiomatic-decompose axiomatic-review
---

Slide 71 gives the second of three cases under the heading "Case 2: Number of DPs > Number of FRs: Redundant Design". The text reads: "When there are more design parameters than the functional requirements, the design is called a redundant design. A redundant design may or may not violate the Independence Axiom."

Slide 72 shows two FRs and five DPs. It cites "Theorem 3 in Appendix 1-A" of Suh's book without giving the theorem.

|     | DP1 | DP2 | DP3 | DP4 | DP5 |
|-----|-----|-----|-----|-----|-----|
| FR1 | A11 | 0   | A13 | A14 | A15 |
| FR2 | A21 | A22 | 0   | A24 | 0   |

The deck gives no comment on the matrix. The entries show why the answer is "may or may not":

- DP2 changes only FR2. DP3 and DP5 change only FR1.
- DP1 and DP4 each change the two FRs.

Hold DP1, DP4, and DP5 fixed and adjust DP3 and DP2 to get a diagonal matrix. Adjust DP1 and DP4 instead, and the matrix is full. To keep the FRs independent, select which DPs to adjust and which to hold fixed.

The [van seat](ex-van-seat.md) is also redundant: "This design has one FR ... This is a function of 10 DPs" (slide 56).

Slide 81 lists "Having more DPs than the number of FRs" as mistake iii among the [common mistakes](common-mistakes.md). Refer to [more DPs than FRs](mistake-excess-dps.md).

The other cases are fewer DPs than FRs ([Theorem 1](theorem-1-insufficient-dps.md)) and equal counts (the [ideal design](ideal-design.md) if independence holds).

## Links

- judged-by: [design matrix](design-matrix.md)
- contrasts-with: [ideal design](ideal-design.md), [Theorem 1](theorem-1-insufficient-dps.md)
