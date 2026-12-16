---
id: abstraction-level
type: heuristic
title: The right level of abstraction
summary: Set the abstraction level that gives independent essential FRs. Too much detail adds a solution; too little detail only restates the customer need.
sources: homay-2026 p10 p11 p12
skills: axiomatic-formulate
---

The paper treats abstract thinking as central to [problem formulation](problem-formulation.md). Examine the general properties first. Save the details for later, because they can lose value as the design changes.

The paper gives two errors: too much detail and too little.

| Level | What happens | Node |
|-------|--------------|------|
| Too concrete | Details enter too early. A design choice ends up inside an FR, and the designer meets imaginary complexity. | [premature detail](premature-detail.md), [how in the what](how-in-what.md), [imaginary complexity](imaginary-complexity.md) |
| Right | The needs are decomposed into independent functions, and detailed considerations are deferred. | [essential FR](essential-fr.md) |
| Too coarse | One FR that merely restates the business narrative, or that mixes the what and the how of the business domain and the functional domain. | [narrative restatement](narrative-restatement.md) |

The paper states the target: "The only acceptable level at this stage is the level that results in capturing essential FRs." (page 11) Divide the customer attributes into independent FRs. Do not just reword the need.

**Check.**

1. Does the list only restate the need? Divide the need into functions.
2. Does an FR depend on one way to build the system? It is a [derived FR](derived-fr.md). Write it after you select its parent DP.

**The paper's example.** A flying object needs lift, thrust and maneuver. Landing comes later when the designer decomposes lift ([flying object](ex-flying-object.md)).

The paper compares this step with the study of basic properties in physics and chemistry. What makes a substance act as a fluid, regardless of its contents? Suh calls this step the hardest part of design.

## Links

- part-of: [problem formulation](problem-formulation.md)
- fixes: [premature detail](premature-detail.md), [how in the what](how-in-what.md), [narrative restatement](narrative-restatement.md)
