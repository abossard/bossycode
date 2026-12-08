---
id: mistake-excess-dps
type: pitfall
title: Mistake iii: more DPs than FRs
summary: The design has more DPs than FRs. It is a redundant design, which can keep or break the independence of the FRs.
sources: suh-ch10 s55 s56 s71 s72 s81
skills: axiomatic-review
---

Slide 81 lists the mistake as "Having more DPs than the number of FRs". Slide 71 gives the name for such a design, the [redundant design](redundant-design.md), and its risk: it "may or may not violate the Independence Axiom."

The deck does not state in words why extra DPs cause a mistake. Two slides show their effects.

The matrix on slide 72 has two FRs and five DPs. DP1 and DP4 each change the two FRs. An extra DP of this kind gives another path for a change to one FR to reach the other.

The [van seat](ex-van-seat.md) has one FR, the span F, and ten linkages as DPs (slide 56). Slide 55 gives each link's effect on the error in F. The effect runs from 1.48 mm per mm for L24 to 12.06 mm per mm for L56. Each DP adds its own variation to the one FR. Equation (f) on slide 56 shows the sum. Refer to [robust design](robust-design.md).

The opposite mistake is too few DPs, which always gives a coupled design ([Theorem 1](theorem-1-insufficient-dps.md)). The [ideal design](ideal-design.md) lies between the two cases, with one DP for each FR.

**Check.** Count the DPs and FRs at each level. For each DP above the FR count, ask which FR needs it. A designer can hold or remove a DP that no FR needs.

## Links

- part-of: [common mistakes](common-mistakes.md)
- leads-to: [redundant design](redundant-design.md)
- contrasts-with: [ideal design](ideal-design.md)
