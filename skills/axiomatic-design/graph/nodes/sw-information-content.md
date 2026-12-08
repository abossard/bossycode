---
id: sw-information-content
type: bridge
title: Information content for software choices
summary: In software, a service level objective sets a design range. Test data sets a system range. Teams can compare candidates by information content.
sources: bridge
skills: axiomatic-select
---

This node gives our reading. The [Information Axiom](information-axiom.md) needs two values for every FR. It needs the customer's [design range](design-range.md) and the candidate's [system range](system-range.md). Software teams use other names for the two values.

| Axiomatic Design | In a software project |
|------------------|-----------------------|
| Design range | An acceptance bound: p95 latency at most 200 ms, error rate under 0.1 %, cold start under 2 s, a monthly cost under a budget. |
| System range | What the candidate delivers: percentiles from a load test, a benchmark run, an incident history, a vendor's stated limits. |
| [Common range](common-range.md) | The share of the delivered distribution that lies inside the bound. |
| [Information content](information-content.md) | log2 of one over that share, in bits. |

Record the source of every system range. The weakest source limits the result. Use `measured` for a team's load test, `stated` for a vendor or author value, and `estimated` for a guess. Measure a `stated` or `estimated` range when that FR decides the choice.

How to use the result:

- A candidate with no overlap for one FR has infinite information content. Drop that candidate from the choice, despite its other strengths. The [house example](ex-buying-a-house.md) shows this result for town A.
- The deck's example uses no weights. Each FR counts through its own probability. If an FR seems less important, ask whether it belongs in the minimum set.
- To lower the bits of a selected design, move the mean toward the target or cut the variation ([bias and variance](bias-and-variance.md)). Widening the design range also lowers them, and only the customer can agree to that.

Three limits:

- Add FR bits only when the FRs stay independent. In a [decoupled design](decoupled-design.md), earlier DPs change the probability of a later FR. In a [coupled design](coupled-design.md), the sum understates the difficulty. Check the [Independence Axiom](independence-axiom.md) first.
- Read `a..b` as a uniform distribution, as the deck does. Real latency has a long tail. Write a normal distribution as `N(mean, sd)`, or state the measured share inside the bound.
- One number hides the strength of its evidence. Keep the evidence labels next to the result.

`python3 ../../tools/adx.py info <file>` reads a table with a "Design range" column and one column per candidate. It prints bits for each FR, totals, and the rank order.

## Links

- interprets: [Information Axiom](information-axiom.md), [information content](information-content.md), [design range](design-range.md), [system range](system-range.md)
- requires: [Independence Axiom](independence-axiom.md)
