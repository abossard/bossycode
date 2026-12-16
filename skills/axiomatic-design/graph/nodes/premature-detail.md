---
id: premature-detail
type: pitfall
title: Pitfall: too much detail too early
summary: Early detail hides uncertainty and fixes design choices before the team knows the problem. It can create false confidence and cause costly changes.
sources: homay-2026 p1 p11
skills: axiomatic-formulate
---

The paper opens with Jackson's shorter version of a quote by John von Neumann: "There is no sense in being precise when you don't know what you are talking about."

Too much detail at the start of problem formulation has three effects (page 1):

- It hides uncertainty.
- It fixes design decisions too early.
- It leads the team to think that it knows what the design must do when it does not.

These effects make wrong goals and costly changes during development more likely.

**What to do instead.** Start with abstract requirements in a [solution-neutral](solution-neutral.md) environment. Move between the problem and solution as you decompose. Use each design decision to state the requirements for the next level more clearly ([zigzagging](zigzagging.md)).

Details that matter at the start can lose importance later. In the section on abstract thinking, the paper says that "jumping into design details too early can introduce what Suh calls imaginary complexity" (page 11). Refer to [imaginary complexity](imaginary-complexity.md).

The opposite error is to stay too general: [narrative restatement](narrative-restatement.md). Refer to [right level of abstraction](abstraction-level.md) for the distinction.

## Links

- leads-to: [imaginary complexity](imaginary-complexity.md)
- violates: [solution-neutral](solution-neutral.md)
- contrasts-with: [narrative restatement](narrative-restatement.md)
