---
name: ousterhout-review
description: Apply Ousterhout's deep modules and information hiding to architecture reviews and code surveys in any language. Use when a change adds layers, pass-through methods, or new module boundaries, when an interface leaks details, when a user wants a boundary map, or when a user asks for a Philosophy of Software Design review.
---

# Ousterhout review

Accept a question, design proposal, subsystem, or diff.
Keep implementation and test files read-only.
Save only the design or review files that the user asked for.

## Compose available skills

Use `codebase-design` for shared architecture terms when available.
Invoke `improve-codebase-architecture` when available, passing the request, scope, output format, stop point, mutation limits, and Ousterhout criteria below.
For a scoped review, request findings only rather than a wide survey or interview.
When that skill is not available, assess the scope directly with this lens.
Return source-backed findings, useful alternatives, and unresolved evidence gaps.

## Ousterhout criteria

- Put substantial behavior behind simple interfaces. Judge complexity by what callers must know: invariants, ordering, errors, and configuration.
- Hide design decisions that can change. Check if a data or policy change stays inside one module instead of spreading across callers.
- Prefer deeper modules over extra layers that only forward calls. Tell which caller duties disappear and which new duties the change adds.
- In existing code, decrease complexity or keep it stable for additions. Keep agreed behavior visible, and report real costs rather than cleanup guesses.

## Evidence and visuals

Read [metric interpretation](metrics.md) when measurements or git history guide the review.
Leave unavailable values unmeasured.
Use [visual guidance](visual-design.md) for requested maps or boundary changes.
Finish when the review has concrete evidence and explicit uncertainty.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, plus exact code identifiers in backticks.
