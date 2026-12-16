---
name: axiomatic-decompose
description: Build a design from confirmed functional requirements with Axiomatic Design. Select one design parameter per functional requirement, check the design matrix at every level, keep it uncoupled or decoupled, and decompose by zigzagging. Use when building an architecture, module boundaries, interfaces, a data model, or a build order, or when checking a planned design for coupling.
---

# Decompose by zigzagging

Follow these six steps:

1. **Start with confirmed requirements.** If no one confirmed the requirements, run `axiomatic-formulate` first. If the requirements are still unconfirmed, design one level and mark it provisional.
2. **Select one DP per FR.** Name each DP with a noun. If more than one candidate fits, use `axiomatic-select`.
3. **Write the design matrix.** Use a Markdown table with an FR in each row. Mark effects with `X` and no effect with `0`. Use `?` for unchecked cells. Give the reason for each `X` outside the diagonal.
4. **Classify the matrix.** Run `python3 tools/adx.py matrix <file>` from the directory of this file. Let the tool order the rows and columns.
5. **Decompose to the next level.** Derive child FRs only from the DP you selected. Record the system constraints. Stop when you can build a DP without another design decision.
6. **Check the parent matrix.** If a child DP changes an FR in another branch, mark `X` in the parent matrix. Classify it again.

Use the result from step 4:

- **Uncoupled design:** Go to step 5.
- **Decoupled design:** Record the sequence from the tool for building and tuning the design. Then go to step 5.
- **Coupled design:** Repair it before you continue. Change, add, split, or replace a DP to remove a coupling mark. Or take the FRs back to the person.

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
## Level 1
| FR | DP |
<matrix>
Class: decoupled. Sequence: DP1, then DP2.
Why (FR2, DP1): <reason>
Constraints from DP1: <limits on lower levels>
```

Use a dot in the number for each child FR (`FR1.1`).
Refer to [documentation search](examples/decompose-doc-search.md) for the example with two levels.
If a repair moves a module boundary, run `ousterhout-review`.
