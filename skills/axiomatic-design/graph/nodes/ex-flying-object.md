---
id: ex-flying-object
type: example
title: Example: flying object
summary: A flying object needs lift, thrust, and maneuver. Landing comes at a lower level after the designer selects a way to give lift.
sources: homay-2026 p11 p12
skills: axiomatic-formulate
---

The paper uses this case to show the [right level of abstraction](abstraction-level.md).

**The need.** A customer needs a flying object.

**The essential FRs.** The designer does not state the need again in the functional domain. The paper states [essential FRs](essential-fr.md) "such as":

- Lift
- Thrust
- Maneuver

**Why landing is not on the list.** The paper asks this question. It states that landing "emerges from the decomposition of 'lift' into lower-level FRs that regulate lift". The lower-level FRs balance the weight and sustain flight. They can also reduce lift under controlled conditions for descent and landing.

Landing is a [derived FR](derived-fr.md). The selected lift method sets the wording. The next-level FRs can include landing wheels or landing skids, according to the DPs that meet the lift FR.

**What the case teaches (our summary).**

- A single FR that states the need again is too general ([narrative restatement](narrative-restatement.md)).
- A list that already contains landing, wheels, or skids is too concrete.
- The right level names the functions that flight cannot lack. The process leaves the rest to [zigzagging](zigzagging.md).

The paper compares this level of abstraction with basic properties in physics and chemistry. Such properties make a substance act as a fluid, regardless of its composition.

## Links

- illustrates: [abstraction level](abstraction-level.md), [essential FR](essential-fr.md), [derived FR](derived-fr.md), [narrative restatement](narrative-restatement.md)
