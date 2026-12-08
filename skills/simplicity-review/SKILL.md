---
name: simplicity-review
description: Review code or proposed changes using Grokking Simplicity's data, calculations, actions, shared-value ownership, and effect timing across languages. Use when a diff or design moves side effects, changes shared state, changes effect order or retries, or when a user asks for a Grokking Simplicity or functional-core review.
---

# Simplicity review

Accept a question, proposal, code scope, or diff.
Keep implementation and test files read-only.
Save only requested review files in the permitted output scope.

## 1. Trace the changed behavior

Read changed operations, callers, and outcomes.
Identify inputs, shared values, state owners, and external effects.
When available, invoke `ponytail-review` for a diff, or `ponytail-audit` for a requested whole-repository complexity audit.
Pass the scope and mutation limits; otherwise do this review directly.
Use Ponytail findings as input, and still apply the checks below when it finds nothing to cut.
Finish this step when you know the scope and behavior, or list every gap.

## 2. Apply the review criteria

Apply the criteria below to real operations, reachable calls, aliases, and nested values.
Read language rules at their true scope.
Finish this step when each operation has a supported class and ownership or timing check, or an explicit uncertainty note.

## 3. Check the relevant cases

Use existing tests and project tools through production interfaces or existing internal access.
Run parametrized decision cases, mutation checks, and effect or failure paths.
Single-threaded tests do not prove concurrent action safety.
Finish this step when each claim has observed evidence or an explicit gap.

## 4. Return the review

Report concrete findings with source paths, behavior impact, the smallest useful refactorings, and remaining uncertainty.
Keep extracted code inside existing owners and interfaces.
Finish when you account for all scoped operations.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, plus exact code identifiers in backticks.

## Review criteria

### Data

Keep shared data immutable.
Return new values on updates, copy changed nested paths, and protect values sent to mutating code.
Local changes to fresh, unshared values can stay private.
Check aliases before trusting a mutability annotation.

### Calculations

Calculations return results from explicit value inputs or immutable constants.
Keep calculations free of mutable external reads and side effects.
An action can call a calculation without turning that helper into an action.
Mark unknown callees uncertain.

### Actions

Actions change results by when or how often they run: mutable reads, I/O, time, and randomness.
Inspect default arguments, getters, callbacks, and injected objects for hidden effects.
Receiving an effectful service differs from calling it.
For moved actions, check lock, transaction, retry, and cancellation scopes, plus order, rate, errors, and concurrency.
Record intentional changes and unresolved risks.
