---
id: compound-fr
type: pitfall
title: Pitfall: more than one FR in one statement
summary: One FR statement must not hold two requirements. The paper names this mistake as one result of writing a design choice into an FR.
sources: homay-2026 p10; suh-ch10 s6
skills: axiomatic-formulate
---

The paper says that statements like "receive a call over electromagnetic waves" are "violating the independence of FRs by capturing more than one FR in a single FR statement" (page 10).

The statement combines a function, receiving a call, with a limit on how to do it, using electromagnetic waves. The paper gives no other form of this mistake.

**Why it breaks the definition.**

The deck calls FRs "a minimum set of independent requirements". It adds: "By definition, each FR is independent of every other FR at the time the FRs are established" (slide 6). Each independent FR has its own row in the [design matrix](design-matrix.md). In our reading, when two requirements share one row, the designer cannot assign a DP to each.

**Examples from the paper.** Each essential FR names one function: "receive a call", "make a call", "go forward", "stop", "lift", "thrust". The tank-level FR adds a constraint and a design range, not a second function ([acceptance of essential FRs](fr-acceptance.md)).

This mistake often also puts a [design choice inside the FR](how-in-what.md).

## Links

- violates: [the definition of a functional requirement](functional-requirement.md)
- contrasts-with: [acceptance of essential FRs](fr-acceptance.md)
