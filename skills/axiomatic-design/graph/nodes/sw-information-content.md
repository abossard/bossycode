---
id: sw-information-content
type: bridge
title: Information content for software choices
summary: In software, a service level objective sets a design range. Test data sets a system range. Teams can compare candidates by information content.
sources: bridge
skills: axiomatic-select
---

To apply the [Information Axiom](information-axiom.md), use two ranges for each FR: the customer's [design range](design-range.md) and the candidate's [system range](system-range.md). The table gives our reading for software.

| Axiomatic Design | In a software project |
|------------------|-----------------------|
| Design range | An acceptance bound: p95 latency at most 200 ms, error rate under 0.1 %, cold start under 2 s, a monthly cost under a budget. |
| System range | What the candidate delivers: percentiles from a load test, a benchmark run, an incident history, a vendor's stated limits. |
| [Common range](common-range.md) | The share of the delivered distribution that lies inside the bound. |
| [Information content](information-content.md) | log2 of one over that share, in bits. |

Record the source of each system range. The weakest source limits confidence in the result. Use `measured` for a team's load test, `stated` for a value from a vendor or author, and `estimated` for a guess. Measure any `stated` or `estimated` range that can decide the choice.

How to use the result:

- If a candidate has no overlap for one FR, its information content is infinite. Rule it out even if it meets the other FRs. The [house example](ex-buying-a-house.md) shows this for town A.
- The deck's example uses no weights. Each FR counts through its own probability. If an FR seems less important, ask whether it belongs in the minimum set.
- To reduce information content, move the mean toward the target or reduce variation ([bias and variance](bias-and-variance.md)). A wider design range also helps, but only the customer can approve it.

Three limits:

- Add the bits for each FR only if the FRs stay independent. In a [decoupled design](decoupled-design.md), earlier DPs change the chance of meeting a later FR. In a [coupled design](coupled-design.md), the sum understates the difficulty. Check the [Independence Axiom](independence-axiom.md) first.
- Read `a..b` as a uniform distribution, as the deck does. Real latency has a long tail. Write a normal distribution as `N(mean, sd)`, or state the measured share inside the bound.
- The result alone does not show the quality of the evidence. Keep the evidence labels next to it.

`python3 ../../tools/adx.py info <file>` reads a table with a "Design range" column and one column per candidate. It prints bits for each FR, totals, and the rank order.

## Links

- interprets: [Information Axiom](information-axiom.md), [information content](information-content.md), [design range](design-range.md), [system range](system-range.md)
- requires: [Independence Axiom](independence-axiom.md)
