---
id: problem-formulation
type: method
title: Problem formulation
summary: Problem formulation changes customer needs and input constraints into a minimum set of independent essential FRs. It ends when each FR has a design range.
sources: homay-2026 p1 p3 p4 p5
skills: axiomatic-formulate
---

Problem formulation is the first [mapping](mapping.md) in Axiomatic Design. It moves from the customer domain, or business domain, to the functional domain. Its result is a set of [essential FRs](essential-fr.md).

The paper calls this step "arguably the most critical step in every design framework". It says that teams often overlook it, misunderstand it, or do it badly. A poor formulation leads to a design that fails the task or has too much complexity (page 4).

**Why it is hard.** A team can apply the two axioms and design equations only after it states the essential FRs. These rules check a design, but they do not turn needs into FRs. Evaluation uses deductive inference, and formulation uses induction and abduction ([inference modes](inference-modes.md)). The team can start with incomplete observations.

**What the designer does.** The paper gives no numbered procedure. Its sections give these steps:

1. Record the needs as [customer attributes](customer-attribute.md), together with the [input constraints](input-constraint.md).
2. Write them in [solution-neutral](solution-neutral.md) form at the right [level of abstraction](abstraction-level.md). Keep each function independent and non-substitutable ([non-substitutability test](non-substitutability-test.md)).
3. Keep the set at its minimum size. The FRs must stay independent.
4. Give each FR its input constraints and [design range](design-range.md) ([acceptance](fr-acceptance.md)).

**Completion.** Formulation "is completed when the design range for the FRs, along with the relevant constraints, has been defined" (page 4).

The paper sets one result criterion. Practitioners from different fields must judge what the system must do in the same way. Refer to [same essential FRs across designers](designer-invariance.md).

## Links

- part-of: [design process](design-process.md)
- refines: [mapping](mapping.md)
- requires: [customer attribute](customer-attribute.md), [input constraint](input-constraint.md), [inference modes](inference-modes.md)
- leads-to: [essential FR](essential-fr.md)
