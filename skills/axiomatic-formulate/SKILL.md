---
name: axiomatic-formulate
description: Turn customer needs into a minimum set of independent, solution-neutral functional requirements with design ranges and input constraints before design starts (Axiomatic Design problem formulation). Use when starting a spec, PRD, RFC, feature, or system design, when requirements name technologies or mix what with how, when requirements are vague or too many, or when the user asks what a system must do.
---

# Formulate the problem

Follow these six steps:

1. **Set solutions aside.** List any technology, control for a user interface, or architecture that the person names. Ask which items are mandatory. Put those items under constraints.
2. **Write only essential FRs.** Start each FR with a verb and state one function from the customer needs. Set derived FRs aside. Put limits on the whole system under constraints.
3. **Add a design range to each FR.** State its bounds. If the request gives none, write a question.
4. **State the basis.** Mark each requirement and range as `stated`, `inferred`, or `guessed`. Write a question for each `guessed` item.
5. **Check the draft.** Run `python3 tools/adx.py frlint <file>` from the directory of this file. Apply the checks as questions to each line. Look for solutions outside the product too.
6. **Stop for confirmation.** Put questions that can change a requirement first. Ask the person to confirm or correct the list before you design a solution.

If nobody can answer, mark the list `unconfirmed`.

## Writing rules

Use strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Use at most 20 words per procedural sentence and 25 per descriptive sentence.
- Use at most 6 sentences per paragraph and 3 words per noun cluster.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words and the terms in [GLOSSARY.md](GLOSSARY.md).
- Answer first in the person's words. If the person uses `FR`, `DP`, or other glossary terms, you can use them there too.
- Put tables below the answer or in the requested file. Leave no extra files.
- For saved files, run `python3 tools/adx.py stelint <file>`.

## Record

```markdown
## Requirements (recommended | confirmed by <who> | unconfirmed)
| FR | Statement | Design range | From | Basis |

## Constraints
## Parked solutions
## Open questions
```

Compare weak and better statements in [pairs](examples/formulate-pairs.md). Refer to [account recovery](examples/formulate-account-recovery.md) for a full record.
