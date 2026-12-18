---
name: simplicity-review
description: Review code or proposed changes using Grokking Simplicity's data, calculations, actions, shared-value ownership, and effect timing across languages. Use when a diff or design moves side effects, changes shared state, changes effect order or retries, or when a user asks for a Grokking Simplicity or functional-core review.
---

# See what reads or changes shared values

| Start with | Finish with |
|------------|-------------|
| A proposed change | The values it can change and the effects it can cause |

Review a question, proposal, part of the code, or diff.
Do not edit code or tests. Save only the review files that the user requests, in the permitted location.

## Trace one change

Read the operations that change. Trace what calls them and what they do.
List the inputs, shared values, owners of state, and external effects.
If available, use `ponytail-review` for a diff or `ponytail-audit` for a requested review of complexity across the repository.

Give the other skill the scope and edit limits. Before moving on, state the scope, behavior, and any gaps.

## Name what each operation does

- Use the [criteria for data, calculations, and actions](criteria.md).
- Check the actual operations and their calls. Include aliases and nested values.
- Show why each rule applies. Check who owns the values and when each action occurs.
- State what you cannot check.

## Check what can fail

Use existing tests and project tools. Go through production interfaces or existing access to internal code.
Run parametrized cases for decisions. Check mutations, effects, and failures.
Tests on one thread do not prove that simultaneous actions are safe.
Show what you observed for each claim or state what you could not check.

## Tell the person what to change

Give source paths and tell how each finding changes behavior. Recommend the smallest useful refactoring and state what remains uncertain.
Keep any extraction within existing owners and interfaces.
Account for all operations in scope.

Write the review in strict ASD-STE100. Keep exact code identifiers. Use `stop-slop` if available.
