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

1. If the system does not do this, do persons still call it the same kind of system?
2. If another function takes this place, do persons still call it the same kind of system?

If the answer is no, the FR is essential. If the answer is yes, the candidate is not essential. It can be a [derived FR](derived-fr.md) that belongs to one way of building the system.

**The paper's cases.**

- A road vehicle has the essential FRs go forward, go backward, stop, and turn. Remove one, and the item stops being a road vehicle ([road vehicle](ex-road-vehicle.md)).
- A phone must receive a call and make a call. A device that cannot do these two actions is not a phone ([phone](ex-phone.md)).

**Why the test carries weight.** Essential FRs state the key properties of the customer needs. [Zigzagging](zigzagging.md) can build a correct decomposition only when the team selects these FRs correctly. [Theorem S3](theorem-s3.md) says that later work cannot repair an error here.

The paper says that a team can use a prototype, when practical, to select the essential FRs correctly.

## Links

- part-of: [problem formulation](problem-formulation.md)
- requires: [functional requirement](functional-requirement.md)
