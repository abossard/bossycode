---
id: solution-neutral
type: heuristic
title: Solution-neutral
summary: An FR states what the design must do when no solution term appears. The paper says that full neutrality applies only to essential FRs.
sources: suh-ch10 s28; homay-2026 p1 p8 p9 p10
skills: axiomatic-formulate
---

Slide 28 asks: "What are the FRs of a face seal that must isolate the lubricated section from the abrasives of the external environment?" It answers: "There are many FRs. They must be defined in a solution neutral environment." The case is in [the face seal example](ex-face-seal.md).

An FR stays solution-neutral when it states what the design must do and names no means. The paper says that essential FRs "should describe what the system must achieve, not how it will be realized. Violating this principle introduces premature design decisions and undermines the axiomatic design process from the outset." (page 8) Page 1 calls a solution-neutral environment for formulation "a must".

**Check.** Read the FR and ask whether two different designs can meet it. If the statement names a technology, component, or medium, that part is a design choice. Move that part to the [design parameters](design-parameter.md).

The paper's own example of failing the check is "receive a call over electromagnetic waves" (page 10). The transmission medium is a design choice, and the FR is "receive a call". Refer to [how in what](how-in-what.md) and [the phone example](ex-phone.md).

**Limit.** The paper says that Suh asks for solution-neutral FRs at all levels. It then argues that complete neutrality "is feasible only for the essential FRs" (page 9). After [zigzagging](zigzagging.md) starts, each [derived FR](derived-fr.md) comes from the DPs above it and their [system constraints](system-constraint.md).

The paper gives one exception. The lower FRs stay solution-neutral when the design stays uncoupled across levels. The same holds when higher-level DPs do not limit or change the lower FRs (page 9).

## Links

- fixes: [how in what](how-in-what.md), [premature detail](premature-detail.md)
- requires: [functional requirement](functional-requirement.md)
- part-of: [problem formulation](problem-formulation.md)
