---
id: ex-tank-level
type: example
title: Example: tank level
summary: State what the system must measure and how soon. Leave the sensor, bus, and display out of the requirement.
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

**The requirement.**

Measure the tank level continuously within 10 ms to 50 ms.

The requirement names no sensor, bus, or display. It states one function. The constraint and range set when to do it and which results are permitted.

**What comes next.** The selected design choices set the requirements at the next level. These requirements include [system constraints](system-constraint.md) from higher levels.

## Source notation

"FR1: Measure the tank level continuously within 10 ms to 50 ms."

## Links

- illustrates: [acceptance of essential FRs](fr-acceptance.md), [essential FR](essential-fr.md), [input constraint](input-constraint.md), [design range](design-range.md)
- contrasts-with: [compound FR](compound-fr.md)
