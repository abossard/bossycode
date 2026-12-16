---
id: robust-design
type: concept
title: Robust design
summary: A robust design keeps its FRs inside their design ranges when DPs change. Remove bias and decrease variance to lower information content.
sources: suh-ch10 s22 s55 s56 s81
skills: axiomatic-select
---

The deck uses the term in three places.

Slide 81 gives the opposite as the fourth common mistake: "not creating a robust design -- not minimizing the information content through elimination of bias and reduction of variance". A robust design has low [information content](information-content.md). Its [system range](system-range.md) stays inside its [design range](design-range.md). Refer to [bias and variance](bias-and-variance.md) for the two methods.

Slide 22 links robustness to the design matrix: "Coupling decreases the design range and thus robustness!!" Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

Slides 55 and 56 compare two approaches in the [van seat example](ex-van-seat.md). The seat has one FR: the span F between the front leg and rear latch. It has ten linkages as DPs.

- The traditional approach uses statistical process control. Step (a) says: "Analyze the linkage to determine the sensitivity of the error." Slide 55 lists the sensitivity of each link but gives no next step.
- Slide 56 presents robust design as a "New Manufacturing Paradigm". It writes the span as a function of the ten DPs and gives the variation in the span:

```
F = f(DP1, DP2, … DP10)                                           (e)
δF = (∂f/∂DPx)·δDPx + Σ (∂f/∂DPi)·δDPi     for i = 1 to 10, i ≠ x    (f)
```

The slide ends: "What we want to do is to make δF=0".

Equation (f) separates DPx from the sum for the other nine DPs. The deck gives no reason. The equation suggests that DPx cancels the total variation from the other DPs.

## Links

- fixes: [no robust design](mistake-not-robust.md)
- satisfies: [Information Axiom](information-axiom.md)
- requires: [bias and variance](bias-and-variance.md)
