---
id: ex-flying-object
type: example
title: Example: flying object
summary: A flying object needs lift, thrust, and maneuver. Landing comes at a lower level after the designer selects a way to give lift.
sources: homay-2026 p11 p12
skills: axiomatic-formulate
---

The paper uses a flying object to show the [right level of abstraction](abstraction-level.md).

**The need.** A customer needs a flying object.

**The essential FRs.** In the functional domain, state what the object must do. Do not restate the need. The paper lists [essential FRs](essential-fr.md) "such as":

- Lift
- Thrust
- Maneuver

**Why landing is not on the list.** The paper says that landing "emerges from the decomposition of 'lift' into lower-level FRs that regulate lift". These FRs specify how to balance weight and sustain flight. They can also specify how to reduce lift under controlled conditions for descent and landing.

Landing is a [derived FR](derived-fr.md). The selected method of lift determines how to state it. The FRs at the next level can include landing wheels or skids, depending on the DPs that meet the lift FR.

**What the case teaches (our summary).**

- A single FR that states the need again is too general ([narrative restatement](narrative-restatement.md)).
- A list that already contains landing, wheels, or skids is too concrete.
- At the right level, name the functions that make flight possible. Use [zigzagging](zigzagging.md) to find the rest.

The paper compares this level of abstraction with the study of basic properties in physics and chemistry. For example, some properties make a substance act as a fluid regardless of its composition.

## Links

- illustrates: [abstraction level](abstraction-level.md), [essential FR](essential-fr.md), [derived FR](derived-fr.md), [narrative restatement](narrative-restatement.md)
