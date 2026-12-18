---
name: ousterhout-review
description: Apply Ousterhout's deep modules and information hiding to architecture reviews and code surveys in any language. Use when a change adds layers, pass-through methods, or new module boundaries, when an interface leaks details, when a user wants a boundary map, or when a user asks for a Philosophy of Software Design review.
---

# Find which details leak across modules

| Start with | Finish with |
|------------|-------------|
| A design or change | The details that a module can hide from its callers |

Review a question, proposal, subsystem, or diff.
Do not edit code or tests. Save only the design or review files that the user requests.

## Check what each caller must know

| Look for | Check |
|----------|-------|
| An interface that does not hide much work | List the rules, order, errors, and configuration that a caller must know. |
| A detail that more than one module knows | Check if one module can handle a change to the detail on its own. |
| A layer that only forwards calls | Say which duties the layer removes from callers and which it adds. |
| A change that adds complexity | State what must stay the same. Report costs with evidence. |

## Use other skills if they help

- Use `codebase-design` for shared design terms if available.
- If `improve-codebase-architecture` is available, give it the request, scope, output format, stop point, edit limits, and criteria.
- For a set scope, ask for findings only. If the skill is not available, apply the criteria yourself.

## Evidence and visuals

Read [metric interpretation](metrics.md) when you use measurements or Git history. Do not guess missing values.
Use the [visual guide](visual-design.md) for requested maps or changes to boundaries.

## Report the findings

Give the source for each finding. Report useful alternatives and gaps in the evidence.
Finish when you can show the evidence and state what remains uncertain.

Write the review in strict ASD-STE100. Keep exact code identifiers. Use `stop-slop` if available.
