---
id: solution-neutral
type: heuristic
title: Solution-neutral
summary: An FR states what the design must do when no solution term appears. The paper says that full neutrality applies only to essential FRs.
sources: suh-ch10 s28; homay-2026 p1 p8 p9 p10
skills: axiomatic-formulate
---

Slide 28 asks: "What are the FRs of a face seal that must isolate the lubricated section from the abrasives of the external environment?" It answers: "There are many FRs. They must be defined in a solution neutral environment." The case is in [the face seal example](ex-face-seal.md).

An FR is solution-neutral when it says what the design must do without specifying how. The paper says that essential FRs "should describe what the system must achieve, not how it will be realized. Violating this principle introduces premature design decisions and undermines the axiomatic design process from the outset." (page 8) Page 1 calls a solution-neutral environment for formulation "a must".

**Check.** Ask whether two different designs can meet the FR. If a technology, component, or medium is a design choice, move that choice to the [design parameters](design-parameter.md).

The paper gives "receive a call over electromagnetic waves" (page 10) as an example that fails the check. The transmission medium is a design choice. The FR is "receive a call". Refer to [how in what](how-in-what.md) and [the phone example](ex-phone.md).

**Limit.** The paper says that Suh asks for solution-neutral FRs at all levels. It then argues that complete neutrality "is feasible only for the essential FRs" (page 9). After [zigzagging](zigzagging.md) starts, each [derived FR](derived-fr.md) comes from the DPs above it and their [system constraints](system-constraint.md).

The paper gives an exception for designs that stay uncoupled across levels. The lower FRs can stay solution-neutral if the higher DPs do not limit or change them (page 9).

## Links

- fixes: [how in what](how-in-what.md), [premature detail](premature-detail.md)
- requires: [functional requirement](functional-requirement.md)
- part-of: [problem formulation](problem-formulation.md)
