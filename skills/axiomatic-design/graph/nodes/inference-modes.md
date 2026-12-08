---
id: inference-modes
type: concept
title: Deductive, inductive and abductive inference
summary: A designer uses deductive inference to check a design with the axioms. The designer uses induction and abduction to form the first FRs, with less certainty.
sources: homay-2026 p4 p5 p12
---

The paper tells about the difficulty of [problem formulation](problem-formulation.md) through three kinds of inference.

| Kind | What it does | Where it appears in design |
|------|--------------|----------------------------|
| Deductive | The conclusion is necessarily true when the premises are true. | Judging a design with the axioms and the design equations. |
| Inductive | A conclusion that is not necessary. It relies on statistical information, such as how often a trait was observed. The paper also describes it as relying on past experience. | Proposing FRs from earlier, similar cases. |
| Abductive | A conclusion that is not necessary. It starts from an incomplete set of observations and goes to the likeliest explanation. | Proposing the FRs that best explain what the customer needs. |

**Deduction in Axiomatic Design.** The paper's example is the [design matrix](design-matrix.md). If the matrix is diagonal, the design is [uncoupled](uncoupled-design.md). If it is triangular, the design is [decoupled](decoupled-design.md). Otherwise it is [coupled](coupled-design.md). The axioms and the design equations give the designer such deductive means to evaluate a design layer by layer.

**Less certainty at the start.** Nothing in the axioms tells the designer how to move from needs to [essential FRs](essential-fr.md). The designer states the problem from complete and incomplete observations in the business domain. The paper calls formulation "an abductive/inductive process" (page 12). The designer infers the most plausible essential FRs from the observed needs.

**After the first mapping.** After the design moves from the functional domain to the physical domain, the task becomes "more of a deductive matter" (page 5). The design can then move in the two directions ([bidirectional design](bidirectional-design.md)).

The paper builds its view of language models on this distinction ([limits of LLMs](llm-limits.md)).

## Links

- supports: [limits of LLMs](llm-limits.md)
- part-of: [problem formulation](problem-formulation.md)
