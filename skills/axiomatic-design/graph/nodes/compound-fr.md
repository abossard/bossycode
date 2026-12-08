---
id: compound-fr
type: pitfall
title: Pitfall: more than one FR in one statement
summary: One FR statement must not hold two requirements. The paper names this mistake as one result of writing a design choice into an FR.
sources: homay-2026 p10; suh-ch10 s6
skills: axiomatic-formulate
---

The paper gives this pitfall in one clause. It says that statements like "receive a call over electromagnetic waves" are "violating the independence of FRs by capturing more than one FR in a single FR statement" (page 10).

The example joins two facts: the function to receive a call and a limit on the means to use. The means are electromagnetic waves. The paper gives no other form of this pitfall.

**Why it breaks the definition.**

The deck calls FRs "a minimum set of independent requirements". It adds: "By definition, each FR is independent of every other FR at the time the FRs are established" (slide 6). A statement with two requirements does not fit a set in which each FR stands alone. Each FR has one row in the [design matrix](design-matrix.md). A designer cannot give one DP to each requirement in a joined statement. That last sentence states our reading.

**What the paper's own FRs look like.** Each essential FR names one function: "receive a call", "make a call", "go forward", "stop", "lift", "thrust". The tank-level FR adds a constraint and a design range to one function. It adds no second function ([acceptance of essential FRs](fr-acceptance.md)).

The pitfall often comes with a [design choice inside the FR](how-in-what.md).

## Links

- violates: [the definition of a functional requirement](functional-requirement.md)
- contrasts-with: [acceptance of essential FRs](fr-acceptance.md)
