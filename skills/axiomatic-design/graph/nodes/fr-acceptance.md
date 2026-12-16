---
id: fr-acceptance
type: method
title: Acceptance of essential FRs
summary: An essential FR is complete when it states the function, its input constraints, and its design range. Record all three during problem formulation.
sources: homay-2026 p4 p9 p10
skills: axiomatic-formulate
---

An [essential FR](essential-fr.md) is complete when it includes its [input constraints](input-constraint.md) and [design range](design-range.md).

**The rule.** The customer domain sets the input constraints, which become part of the essential FRs. "It is crucial that essential FRs explicitly absorb input constraints during problem formulation, as delaying their capture to a later stage could result in poor problem formulation." (page 9)

**Steps.** Follow these steps for each essential FR:

1. State what the system must do.
2. Write the input constraints that apply to the function.
3. Give the permitted range of values.

**Completion.** [Problem formulation](problem-formulation.md) ends when the essential FRs include the input constraints and permitted design ranges.

**The paper's example.** A customer needs a system that reports a tank level. The function is to measure the level. The input constraint is continuous execution, and the design range is 10 ms to 50 ms. The FR reads: "Measure the tank level continuously within 10 ms to 50 ms." Refer to [tank level](ex-tank-level.md).

**What stays out.** [System constraints](system-constraint.md) apply to one design. They follow from the selected DPs and belong in the [derived FRs](derived-fr.md), not in the essential FRs.

**A strategy from the paper.** Optimize the input constraints before you formulate the problem. They can change the number and quality of the essential FRs. This can change the whole design.

## Links

- part-of: [problem formulation](problem-formulation.md)
- requires: [input constraint](input-constraint.md), [design range](design-range.md)
