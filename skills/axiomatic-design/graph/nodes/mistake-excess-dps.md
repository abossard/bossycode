---
id: mistake-excess-dps
type: pitfall
title: Mistake iii: more DPs than FRs
summary: The design has more DPs than FRs. It is a redundant design, which can keep or break the independence of the FRs.
sources: suh-ch10 s55 s56 s71 s72 s81
skills: axiomatic-review
---

Slide 81 lists the mistake as "Having more DPs than the number of FRs". Slide 71 calls this a [redundant design](redundant-design.md). It "may or may not violate the Independence Axiom."

The deck gives no reason for calling extra DPs a mistake, but two examples show their effects.

The matrix on slide 72 has two FRs and five DPs. DP1 and DP4 each change the two FRs. An extra DP of this kind gives a change to one FR another way to change the other.

The [van seat](ex-van-seat.md) has one FR, the span F, and ten linkages as DPs (slide 56). Slide 55 shows each link's effect on the error in F. It ranges from 1.48 mm per mm for L24 to 12.06 mm per mm for L56. Each DP adds variation to the FR. Equation (f) on slide 56 adds these effects. Refer to [robust design](robust-design.md).

Too few DPs always give a coupled design ([Theorem 1](theorem-1-insufficient-dps.md)). An [ideal design](ideal-design.md) has one DP for each FR.

**Check.** Count the DPs and FRs at each level. For each extra DP, ask which FR needs it. If none does, hold that DP fixed or remove it.

## Links

- part-of: [common mistakes](common-mistakes.md)
- leads-to: [redundant design](redundant-design.md)
- contrasts-with: [ideal design](ideal-design.md)
