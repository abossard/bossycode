---
id: problem-formulation
type: method
title: Problem formulation
summary: Problem formulation changes customer needs and input constraints into a minimum set of independent essential FRs. It ends when each FR has a design range.
sources: homay-2026 p1 p3 p4 p5
skills: axiomatic-formulate
---

Problem formulation is the first [mapping](mapping.md) in Axiomatic Design. It turns needs in the customer domain, or business domain, into [essential FRs](essential-fr.md) in the functional domain.

The paper calls this "arguably the most critical step in every design framework". Teams often skip it, misunderstand it, or do it badly. A poor formulation leads to a design that fails the task or is too complex (page 4).

**Why it is hard.** The two axioms and the equations check a design after you state the essential FRs. They do not tell you how to get FRs from needs. Use deduction to check the design and induction and abduction to formulate the problem ([inference modes](inference-modes.md)). You can start with incomplete observations.

**What the designer does.** The paper gives no numbered procedure. These steps summarize its guidance:

1. Record the needs as [customer attributes](customer-attribute.md), together with the [input constraints](input-constraint.md).
2. Write [solution-neutral](solution-neutral.md) FRs at the right [level of abstraction](abstraction-level.md). Keep each function independent and non-substitutable ([non-substitutability test](non-substitutability-test.md)).
3. Keep the set at its minimum size. The FRs must stay independent.
4. Give each FR its input constraints and [design range](design-range.md) ([acceptance](fr-acceptance.md)).

**Completion.** Formulation "is completed when the design range for the FRs, along with the relevant constraints, has been defined" (page 4).

The paper expects practitioners from different fields to agree on what the system must do. Refer to [same essential FRs across designers](designer-invariance.md).

## Links

- part-of: [design process](design-process.md)
- refines: [mapping](mapping.md)
- requires: [customer attribute](customer-attribute.md), [input constraint](input-constraint.md), [inference modes](inference-modes.md)
- leads-to: [essential FR](essential-fr.md)
