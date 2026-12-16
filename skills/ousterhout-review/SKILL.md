---
name: ousterhout-review
description: Apply Ousterhout's deep modules and information hiding to architecture reviews and code surveys in any language. Use when a change adds layers, pass-through methods, or new module boundaries, when an interface leaks details, when a user wants a boundary map, or when a user asks for a Philosophy of Software Design review.
---

# Ousterhout review

Review a question, proposal, subsystem, or diff.
Do not edit code or tests. Save only the design or review files that the user requests.

## Compose available skills

Use `codebase-design` for shared design terms if available.
If `improve-codebase-architecture` is available, pass it the request, scope, output format, stop point, edit limits, and criteria below.
For a review with a defined scope, ask for findings only. Do not ask for a broader survey or interview.
If that skill is not available, apply the criteria directly.
Cite the source for each finding. Report useful alternatives and gaps in the evidence.

## Ousterhout criteria

- Put substantial behavior behind simple interfaces. Check what callers must know about invariants, order, errors, and configuration.
- Hide design decisions that can change. Check if one module can handle a change in data or policy without changes to its callers.
- Prefer deep modules to layers that only forward calls. Say which duties the change removes from callers and which it adds.
- Reduce complexity in existing code or keep it stable when adding behavior. State which behavior must stay the same. Report costs that the evidence supports.

## Evidence and visuals

Read [metric interpretation](metrics.md) when you use measurements or Git history. Do not guess missing values.
Use the [visual guide](visual-design.md) for requested maps or changes to boundaries.
Finish when you can show the evidence and state what remains uncertain.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Use at most 20 words per sentence in a procedure and 25 in a description.
- Use at most 6 sentences in each paragraph and 3 nouns in a row.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, plus exact code identifiers in backticks.
