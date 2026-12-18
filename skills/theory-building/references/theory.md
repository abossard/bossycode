# What a theory gives the team

Code can help you form a mental map of how the parts fit. That is one way to start to build a theory.

A person with the theory can predict which files a change will touch from the request alone. A wrong prediction shows a gap.

A theory helps the team tell why the design has its shape and how to extend it. A document cannot do that on its own.

Each person knows different parts of the design. The team can know more than one person. Researchers call this distributed cognition.

Some readers have only the code to learn from. A reader can make a change that does not fit the design. Then the next reader learns from that change, and the gap can grow.

A theory can fit on one sheet, even for a large project.

## Alive, drifting, or dead

- **Alive:** The maintainers can tell how the design works and extend it.
- **Drifting:** The maintainers still know the original design, but more patches work around it.
- **Dead:** No maintainer knows how to extend the design. The code can still run.

Tests can pass after a change that extends the design or one that weakens it.
Refer to [the notes on Naur, Ryle, and Kuhn](naur-1985.md) for the source concepts.
