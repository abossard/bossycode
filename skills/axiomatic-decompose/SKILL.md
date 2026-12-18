---
name: axiomatic-decompose
description: Build a design from confirmed functional requirements with Axiomatic Design. Select one design parameter per functional requirement, check the design matrix at every level, keep it uncoupled or decoupled, and decompose by zigzagging. Use when building an architecture, module boundaries, interfaces, a data model, or a build order, or when checking a planned design for coupling.
---

# Pick one way to meet each need

| Start with | Finish with |
|------------|-------------|
| Confirmed requirements | Named parts, what they change, and the order to set them |

This skill needs [axiomatic-design](../axiomatic-design/SKILL.md) in the same parent directory.

## Choose and check the parts

1. **Start with confirmed requirements.** If no one confirmed the requirements, run `axiomatic-formulate` first. If the requirements are still unconfirmed, design one level and mark it provisional.
2. **Select one design choice for each need.** Name the choice with a noun. If more than one candidate fits, use `axiomatic-select`.
3. **Show what each choice changes.** Name the needs in the rows and the choices in the columns. Mark an effect with `X`, no effect with `0`, and an unchecked cell with `?`. Give the reason for each `X` outside the diagonal.
4. **Classify the matrix.** Run `python3 ../axiomatic-design/tools/adx.py matrix <file>` from the directory of this file. Let the tool order the rows and columns.

## Use the result

| What the matrix shows | What to do next |
|-----------------------|-----------------|
| Each choice changes only its own need | Continue to the next level. |
| The choices work in one order | Record the build and tuning order. Then continue. |
| One choice prevents a separate setting | Remove an unwanted effect before you continue. Change, add, split, or replace a part. Or take the needs back to the person. |

## Work on the next level

1. Write the needs for each part from the design choice above it. Record the system constraints.
2. If a smaller part changes a need in another branch, mark `X` in the parent matrix. Classify it again.
3. Stop when you can build the part without another design decision.

## Files and examples

Follow the [answer rules](../axiomatic-design/WRITING.md).
Use the [design record](references/record.md) for each level.
Refer to [documentation search](examples/decompose-doc-search.md) for the example with two levels.
If a repair moves a module boundary, run `ousterhout-review`.
