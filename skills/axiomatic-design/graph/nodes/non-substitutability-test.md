---
id: non-substitutability-test
type: heuristic
title: Non-substitutability test
summary: An essential FR changes the system kind when someone removes or swaps its function. Test each candidate by removal and replacement.
sources: homay-2026 p8 p9
skills: axiomatic-formulate
---

The paper gives one test for finding [essential FRs](essential-fr.md):

"an essential FR is a non-substitutable system function: removing it or replacing it with an alternative can change the system's identity." (pages 8 and 9, punctuation adapted)

**Check.** Ask two questions about each candidate FR.

1. If you remove this function, is it still the same kind of system?
2. If you replace this function with another one, is it still the same kind of system?

If the change alters the kind of system, the FR is essential. If the kind stays the same, the candidate is not essential. It can be a [derived FR](derived-fr.md) for one way of building the system.

**The paper's cases.**

- A road vehicle must go forward, go backward, stop, and turn. Remove one function and it is no longer a road vehicle ([road vehicle](ex-road-vehicle.md)).
- A phone must receive calls and make calls. A device without these functions is not a phone ([phone](ex-phone.md)).

**Why it matters.** Essential FRs state the key functions that the customer needs. [Zigzagging](zigzagging.md) only gives a correct decomposition if the essential FRs are correct. [Theorem S3](theorem-s3.md) says that later work cannot fix an error here.

The paper suggests using a prototype, when practical, to help select the essential FRs.

## Links

- part-of: [problem formulation](problem-formulation.md)
- requires: [functional requirement](functional-requirement.md)
