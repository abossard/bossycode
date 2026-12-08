---
name: axiomatic-formulate
description: Turn customer needs into a minimum set of independent, solution-neutral functional requirements with design ranges and input constraints before design starts (Axiomatic Design problem formulation). Use when starting a spec, PRD, RFC, feature, or system design, when requirements name technologies or mix what with how, when requirements are vague or too many, or when the user asks what a system must do.
---

# Formulate the problem

Do these six steps in order:

1. **Park every named solution.** List any named technology, UI control, or architecture apart. Ask if it is mandatory, then move mandated items to constraints.
2. **Keep the set small.** Write only essential FRs straight from customer needs: verb first, one function each. Park derived FRs and move whole-system bounds to constraints.
3. **Add a design range to each FR.** State the bounds for each requirement. If the request gives no bounds, write an open question and do not guess silently.
4. **Mark the basis.** Label each requirement and design range as `stated`, `inferred`, or `guessed`. Write a question for every `guessed` item.
5. **Run the linter.** Run `python3 tools/adx.py frlint <file>` (resolve the path relative to this file). Check each line as a question, and also check for non-product solutions.
6. **Stop for confirmation.** Put questions that can change a requirement first. Ask the person to confirm or correct the list, and do no design work yet.

If nobody can answer, mark the list `unconfirmed`.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, with [GLOSSARY.md](GLOSSARY.md) as the only list of permitted Axiomatic Design terms.
- Answer first in the person's own words. Keep `FR`, `DP`, and other glossary terms out of the primary answer unless the person uses them.
- Put tables after the answer or in the requested file, and leave no extra files.
- For saved files, run `python3 tools/adx.py stelint <file>`.

## Record

```markdown
## Requirements (recommended | confirmed by <who> | unconfirmed)
| FR | Statement | Design range | From | Basis |

## Constraints
## Parked solutions
## Open questions
```

Examples of weak and better statements: [pairs](examples/formulate-pairs.md).
Full record: [account recovery](examples/formulate-account-recovery.md).
