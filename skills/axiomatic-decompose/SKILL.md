---
name: axiomatic-decompose
description: Build a design from confirmed functional requirements with Axiomatic Design. Select one design parameter per functional requirement, check the design matrix at every level, keep it uncoupled or decoupled, and decompose by zigzagging. Use when building an architecture, module boundaries, interfaces, a data model, or a build order, or when checking a planned design for coupling.
---

# Decompose by zigzagging

Do these six steps in order:

1. **Start from confirmed requirements.** Without confirmed requirements, run `axiomatic-formulate` first. With unconfirmed requirements, design one level and label it provisional.
2. **Select one DP per FR.** Name each DP as a noun. When multiple candidates fit, select one with `axiomatic-select`.
3. **Write the design matrix.** Use a Markdown table of `X` and `0` with FRs as rows. Put `?` for unchecked cells, and write the reason for each off-diagonal `X`.
4. **Classify with the tool.** Run `python3 tools/adx.py matrix <file>` (resolve the path relative to this file). Do not reorder rows or columns by hand.
5. **Decompose to the next level.** Derive child FRs only from the selected DP, and record the system constraints. Stop when you can build a DP without another design decision.
6. **Check upward.** When a child DP changes an FR in another branch, add `X` to the parent matrix and classify again.

Act on the matrix class from step 4:

- **Uncoupled design:** continue to step 5.
- **Decoupled design:** permitted. Record the build and tuning sequence from the tool.
- **Coupled design:** repair before decomposition. Remove a coupling mark by changing, adding, splitting, or replacing a DP, or return the FRs to the person.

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
## Level 1
| FR | DP |
<matrix>
Class: decoupled. Sequence: DP1, then DP2.
Why (FR2, DP1): <reason>
Constraints from DP1: <limits on lower levels>
```

Number child FRs with a dot (`FR1.1`).
Worked example over two levels: [documentation search](examples/decompose-doc-search.md).
When a repair moves a module boundary, run `ousterhout-review`.
