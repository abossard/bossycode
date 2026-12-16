---
name: simplicity-review
description: Review code or proposed changes using Grokking Simplicity's data, calculations, actions, shared-value ownership, and effect timing across languages. Use when a diff or design moves side effects, changes shared state, changes effect order or retries, or when a user asks for a Grokking Simplicity or functional-core review.
---

# Simplicity review

Review a question, proposal, part of the code, or diff.
Do not edit code or tests. Save only the review files that the user requests, in the permitted location.

## 1. Trace the changed behavior

Read the operations that change. Trace what calls them and what they do.
List the inputs, shared values, owners of state, and external effects.
If available, use `ponytail-review` for a diff or `ponytail-audit` for a requested review of complexity across the repository.
Pass the scope and edit limits. Apply the checks below whether or not Ponytail finds code to cut.
Before moving on, state the scope, behavior, and any gaps.

## 2. Apply the review criteria

Apply the criteria to actual operations and the calls they can reach. Include aliases and nested values.
Check where each language rule applies.
For each operation, show the evidence for its class and check ownership or timing. State what you cannot verify.

## 3. Check the relevant cases

Use existing tests and project tools. Go through production interfaces or existing access to internal code.
Run parametrized cases for decisions. Check mutations, effects, and failures.
Tests on one thread do not prove that simultaneous actions are safe.
Show what you observed for each claim or state what you could not check.

## 4. Return the review

Give source paths and explain how each finding affects behavior. Recommend the smallest useful refactoring and state what remains uncertain.
Keep any proposed extraction within existing owners and interfaces.
Account for all operations in scope.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Use at most 20 words per sentence in a procedure and 25 in a description.
- Use at most 6 sentences in each paragraph and 3 nouns in a row.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, plus exact code identifiers in backticks.

## Review criteria

### Data

Keep shared data immutable.
Return a new value when you update it. Copy each path to a nested value that changes.
Protect values that you pass to code that can change them.
Local changes to new values can stay private if nothing else shares them.
Check aliases before trusting a mutability annotation.

### Calculations

Calculations use only explicit inputs or immutable constants to return results.
They do not read external values that can change or cause side effects.
A calculation stays a calculation when an action calls it.
Mark calls that you cannot classify.

### Actions

The result or effect of an action depends on when or how often it runs. Examples include reading mutable values, input and output, time, and randomness.
Inspect default arguments, getters, callbacks, and injected objects for hidden effects.
Receiving a service that can cause effects is not the same as calling it.
If an action moves, check the scope of locks, transactions, retries, and cancellation. Check order, rate, errors, and concurrent calls.
Record intentional changes and unresolved risks.
