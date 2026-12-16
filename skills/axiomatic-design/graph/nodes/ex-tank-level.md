---
id: ex-tank-level
type: example
title: Example: tank level
summary: One essential FR states the tank-level function. It also states the continuous input constraint and a design range from 10 ms to 50 ms.
sources: homay-2026 p9 p10
skills: axiomatic-formulate
---

The paper uses a tank to show when an essential FR is complete ([acceptance of essential FRs](fr-acceptance.md)).

**The need.** The customer must know the tank level at all times. The system must report it within 10 ms to 50 ms so the customer can monitor and control it without delay.

**Taken apart.**

| Part | In this case |
|------|--------------|
| The what | Measuring the tank level |
| The [input constraint](input-constraint.md) | Continuous execution |
| The [design range](design-range.md) | 10 ms to 50 ms |

**The essential FR.**

"FR1: Measure the tank level continuously within 10 ms to 50 ms."

The FR names no sensor, bus, or display. It states one function. The constraint and range specify when to perform it and which results are acceptable.

**What comes next.** The selected DPs determine the FRs at the next level. These FRs account for the [system constraints](system-constraint.md) that higher-level design decisions create in principle, according to the paper.

## Links

- illustrates: [acceptance of essential FRs](fr-acceptance.md), [essential FR](essential-fr.md), [input constraint](input-constraint.md), [design range](design-range.md)
- contrasts-with: [compound FR](compound-fr.md)
