---
id: mistake-not-robust
type: pitfall
title: Mistake iv: no robust design
summary: The designer accepts a design without minimizing its information content. The deck says to remove bias and decrease variance.
sources: suh-ch10 s19 s56 s81
skills: axiomatic-review axiomatic-select
---

Slide 81 lists the mistake as "Not creating a robust design -- not minimizing the information content through elimination of bias and reduction of variance".

This mistake breaks the [Information Axiom](information-axiom.md). The line gives the goal, a low [information content](information-content.md), and two means.

- Remove bias. The mean of the [system range](system-range.md) must sit on the target inside the [design range](design-range.md) (slide 19).
- Decrease variance. The system range must fit inside the design range (slide 19).

Refer to [bias and variance](bias-and-variance.md) for the two means.

A design with this mistake meets its FRs only some of the time. Its [common range](common-range.md) is small, so its probability of success is low.

The deck's [van seat example](ex-van-seat.md) puts the alternative in one line. Ten linkages change the seat span F. Slide 56 says: "What we want to do is to make δF=0". Refer to [robust design](robust-design.md).

**Check.** For each FR, state the design range. Estimate the system range of the selected design and compare it with the design range. If the ranges do not match, check the mean first. Then check the spread.

## Links

- part-of: [common mistakes](common-mistakes.md)
- violates: [Information Axiom](information-axiom.md)
- requires: [bias and variance](bias-and-variance.md)
