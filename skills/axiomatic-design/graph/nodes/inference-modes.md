---
id: inference-modes
type: concept
title: Deductive, inductive and abductive inference
summary: A designer uses deductive inference to check a design with the axioms. The designer uses induction and abduction to form the first FRs, with less certainty.
sources: homay-2026 p4 p5 p12
---

The paper compares three kinds of inference in [problem formulation](problem-formulation.md) and design.

| Kind | What it does | Where it appears in design |
|------|--------------|----------------------------|
| Deductive | The conclusion is necessarily true when the premises are true. | Judging a design with the axioms and the design equations. |
| Inductive | A conclusion that is not necessary. It relies on statistical information, such as how often a trait was observed. The paper also describes it as relying on past experience. | Proposing FRs from earlier, similar cases. |
| Abductive | A conclusion that is not necessary. It starts from an incomplete set of observations and goes to the likeliest explanation. | Proposing the FRs that best explain what the customer needs. |

**Deduction in Axiomatic Design.** The paper uses the [design matrix](design-matrix.md) as an example. A diagonal matrix shows an [uncoupled](uncoupled-design.md) design. A triangular matrix shows a [decoupled](decoupled-design.md) design. If neither form is possible, the design is [coupled](coupled-design.md). Use the axioms and equations to check the design at each level.

**Less certainty at the start.** The axioms do not tell you how to get from needs to [essential FRs](essential-fr.md). Use complete or incomplete observations from the business domain to infer the most plausible FRs. The paper calls formulation "an abductive/inductive process" (page 12).

**After the first mapping.** Once you map the functional domain to the physical domain, the work becomes "more of a deductive matter" (page 5). You can then work in the two directions ([bidirectional design](bidirectional-design.md)).

The paper uses this distinction to assess language models ([limits of LLMs](llm-limits.md)).

## Links

- supports: [limits of LLMs](llm-limits.md)
- part-of: [problem formulation](problem-formulation.md)
