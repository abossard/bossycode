---
id: mistake-not-robust
type: pitfall
title: Mistake iv: no robust design
summary: The designer accepts a design without minimizing its information content. The deck says to remove bias and decrease variance.
sources: suh-ch10 s19 s56 s81
skills: axiomatic-review axiomatic-select
---

Slide 81 lists the mistake as "Not creating a robust design -- not minimizing the information content through elimination of bias and reduction of variance".

This mistake breaks the [Information Axiom](information-axiom.md). The deck gives two ways to lower [information content](information-content.md):

- Remove bias. Align the mean of the [system range](system-range.md) with the target inside the [design range](design-range.md) (slide 19).
- Decrease variance. Reduce the spread so that the system range fits inside the design range (slide 19).

Refer to [bias and variance](bias-and-variance.md) for details.

A small [common range](common-range.md) gives a low probability of meeting the FRs.

Ten linkages can change the seat span F in the [van seat example](ex-van-seat.md). Slide 56 gives the goal: "What we want to do is to make δF=0". Refer to [robust design](robust-design.md).

**Check.** For each FR, state the design range and estimate the system range. Compare the ranges. If the system range extends outside the design range, check the mean first. Then check the spread.

## Links

- part-of: [common mistakes](common-mistakes.md)
- violates: [Information Axiom](information-axiom.md)
- requires: [bias and variance](bias-and-variance.md)
