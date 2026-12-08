---
id: robust-design
type: concept
title: Robust design
summary: A robust design keeps its FRs inside their design ranges when DPs change. Remove bias and decrease variance to lower information content.
sources: suh-ch10 s22 s55 s56 s81
skills: axiomatic-select
---

The deck uses the term in three places.

Slide 81 states the term through its opposite. The fourth common mistake is "not creating a robust design -- not minimizing the information content through elimination of bias and reduction of variance". A robust design has low [information content](information-content.md). Its [system range](system-range.md) stays inside its [design range](design-range.md). The same line names the two means. Refer to [bias and variance](bias-and-variance.md).

Slide 22 links robustness to the design matrix: "Coupling decreases the design range and thus robustness!!" Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

Slides 55 and 56 set two approaches side by side in the [van seat example](ex-van-seat.md). The seat has one FR, the span F between the front leg and the rear latch, and ten linkages as DPs.

- The traditional approach uses statistical process control. It starts with step (a): "Analyze the linkage to determine the sensitivity of the error." Slide 55 lists the sensitivity of each link. The deck shows no next step.
- Slide 56 presents robust design as a "New Manufacturing Paradigm". It writes the FR as a function of the ten DPs, then gives its variation:

```
F = f(DP1, DP2, … DP10)                                           (e)
δF = (∂f/∂DPx)·δDPx + Σ (∂f/∂DPi)·δDPi     for i = 1 to 10, i ≠ x    (f)
```

The slide ends: "What we want to do is to make δF=0".

Equation (f) takes DPx out of the sum over the other nine DPs. The deck stops there and does not state the role of DPx. The equation suggests that DPx cancels the total variation from the other DPs.

## Links

- fixes: [no robust design](mistake-not-robust.md)
- satisfies: [Information Axiom](information-axiom.md)
- requires: [bias and variance](bias-and-variance.md)
