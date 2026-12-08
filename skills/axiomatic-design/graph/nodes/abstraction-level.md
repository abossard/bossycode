---
id: abstraction-level
type: heuristic
title: The right level of abstraction
summary: Set the abstraction level that gives independent essential FRs. Too much detail adds a solution; too little detail only restates the customer need.
sources: homay-2026 p10 p11 p12
skills: axiomatic-formulate
---

The paper places abstract thinking at the center of [problem formulation](problem-formulation.md). Abstract thinking looks at the general properties of a thing. It leaves details for later. At this level, abstract information matters more than details that can lose value as the design advances.

The paper gives one error on each side.

| Level | What happens | Node |
|-------|--------------|------|
| Too concrete | Details enter too early. A design choice ends up inside an FR, and the designer meets imaginary complexity. | [premature detail](premature-detail.md), [how in the what](how-in-what.md), [imaginary complexity](imaginary-complexity.md) |
| Right | The needs are decomposed into independent functions, and detailed considerations are deferred. | [essential FR](essential-fr.md) |
| Too coarse | One FR that merely restates the business narrative, or that mixes the what and the how of the business domain and the functional domain. | [narrative restatement](narrative-restatement.md) |

The paper states the target: "The only acceptable level at this stage is the level that results in capturing essential FRs." (page 11) The designer must split the customer attributes into independent FRs. A reworded need does not meet that target.

**Check.**

1. Does the list only restate the need? The level is too coarse, so split the need into functions.
2. Does an FR come from one method that builds the system? The level is too concrete. The FR is a [derived FR](derived-fr.md) that comes later under its DP.

**The paper's example.** A flying object needs lift, thrust and maneuver. Landing comes later when the designer decomposes lift ([flying object](ex-flying-object.md)).

The paper compares this work with the study of basic properties in physics and chemistry. It asks what makes a substance act as a fluid, no matter what it contains. Suh calls this step the hardest part of the design process.

## Links

- part-of: [problem formulation](problem-formulation.md)
- fixes: [premature detail](premature-detail.md), [how in the what](how-in-what.md), [narrative restatement](narrative-restatement.md)
