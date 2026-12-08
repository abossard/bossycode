---
id: premature-detail
type: pitfall
title: Pitfall: too much detail too early
summary: Early detail hides uncertainty and fixes design choices before the team knows the problem. It can create false confidence and cause costly changes.
sources: homay-2026 p1 p11
skills: axiomatic-formulate
---

The paper opens with a sentence that Jackson gives as a crisper version of a quote by John von Neumann: "There is no sense in being precise when you don't know what you are talking about."

The paper applies the quote to requirements. Too much detail at the start of problem formulation has three effects (page 1):

- It hides uncertainty.
- It fixes design decisions too early.
- It creates a false belief that the team knows what the design must do.

Together, these effects raise the risk of wrong goals and costly changes during development.

**What the paper sets against it.** The process starts with abstract requirements in a [solution-neutral](solution-neutral.md) environment. It then uses decomposition and moves between the problem and solution. Each design decision helps the team write the next requirements in clearer steps ([zigzagging](zigzagging.md)).

The section on abstract thinking returns to this point. Details can lose relevance as the design moves forward, and "jumping into design details too early can introduce what Suh calls imaginary complexity" (page 11). Refer to [imaginary complexity](imaginary-complexity.md).

The opposite error stays too general: [narrative restatement](narrative-restatement.md). The graph calls the correct level [right level of abstraction](abstraction-level.md).

## Links

- leads-to: [imaginary complexity](imaginary-complexity.md)
- violates: [solution-neutral](solution-neutral.md)
- contrasts-with: [narrative restatement](narrative-restatement.md)
