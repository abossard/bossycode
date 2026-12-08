---
id: ex-tank-level
type: example
title: Example: tank level
summary: One essential FR states the tank-level function. It also states the continuous input constraint and a design range from 10 ms to 50 ms.
sources: homay-2026 p9 p10
skills: axiomatic-formulate
---

The paper uses this case to show when an essential FR is complete ([acceptance of essential FRs](fr-acceptance.md)).

**The need.** A customer needs a system that reports the tank level at all times, so the current level stays known. The system must update within 10 ms to 50 ms to support monitoring and control without delay.

**Taken apart.**

| Part | In this case |
|------|--------------|
| The what | Measuring the tank level |
| The [input constraint](input-constraint.md) | Continuous execution |
| The [design range](design-range.md) | 10 ms to 50 ms |

**The essential FR.**

"FR1: Measure the tank level continuously within 10 ms to 50 ms."

The FR names no sensor, bus, or display. It states what the system must do and the permitted result. The statement contains one function. The constraint and range add conditions to that function.

**What comes next.** The selected DPs set the next-level FRs, and those FRs absorb [system constraints](system-constraint.md). At a higher level, each design decision in principle creates system constraints, according to the paper.

## Links

- illustrates: [acceptance of essential FRs](fr-acceptance.md), [essential FR](essential-fr.md), [input constraint](input-constraint.md), [design range](design-range.md)
- contrasts-with: [compound FR](compound-fr.md)
