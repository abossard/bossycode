---
name: axiomatic-formulate
description: Turn customer needs into a minimum set of independent, solution-neutral functional requirements with design ranges and input constraints before design starts (Axiomatic Design problem formulation). Use when starting a spec, PRD, RFC, feature, or system design, when requirements name technologies or mix what with how, when requirements are vague or too many, or when the user asks what a system must do.
---

# Say what the system must do

| Start with | Finish with |
|------------|-------------|
| A person's request | A short list of needs with a way to check each one |

This skill needs [axiomatic-design](../axiomatic-design/SKILL.md) in the same parent directory.

## Separate the needs from the solutions

1. **Set solutions aside.** List any technology, control for a user interface, or architecture that the person names. Ask which items are mandatory. Put those items under constraints.
2. **Name each need by what it does.** Start with a verb. Keep only needs that come directly from the request. Put limits on the whole system under constraints.
3. **Say what results are permitted.** Give each requirement a design range. If the request gives no bounds, write a question.
4. **State the basis.** Mark each requirement and range as `stated`, `inferred`, or `guessed`. Write a question for each `guessed` item.
5. **Check the draft.** Run `python3 ../axiomatic-design/tools/adx.py frlint <file>` from the directory of this file. Apply the checks as questions to each line. Look for solutions outside the product too.

## Confirm the list

Put questions that can change a requirement first. Ask the person to confirm or correct the list before you design a solution.

If nobody can answer, mark the list `unconfirmed`.

## Files and examples

Follow the [answer rules](../axiomatic-design/WRITING.md).
Use the [requirements record](references/record.md) for the output.

Compare [weak and better statements](examples/formulate-pairs.md). Refer to the [account recovery record](examples/formulate-account-recovery.md) for a full example.
