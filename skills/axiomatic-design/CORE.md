# Axiomatic Design on one page

The five axiomatic skills use the terms in [GLOSSARY.md](GLOSSARY.md).
Find the source slides and pages in the notes of the [knowledge graph](graph/INDEX.md).

## What and how

[Design](graph/nodes/design.md) moves between what you need and how you get it.
This work spans [four domains](graph/nodes/four-domains.md).
Each domain on the right is the "how" for the domain to its left.

| Domain | Holds | In software ([our reading](graph/nodes/sw-domains.md)) |
|--------|-------|--------------------------------------------------------|
| Customer | [CA](graph/nodes/customer-attribute.md): what the customer wants | A need in the customer's words |
| Functional | [FR](graph/nodes/functional-requirement.md): what the design must do | External behavior with a design range |
| Physical | [DP](graph/nodes/design-parameter.md): what you select for one FR | A module, interface, data structure, algorithm, or setting |
| Process | [PV](graph/nodes/process-variable.md): what makes the DP | Code, pipeline, infrastructure, or owning team |

- Start each **FR** with a verb. State one function and its [design range](graph/nodes/design-range.md), without naming a solution. At each level, use the smallest set of independent FRs.
- Give each **FR** one **DP**. Name the DP with a noun.
- A [constraint](graph/nodes/constraint.md) limits which solutions you can use. It has no DP. An input constraint comes with the task. A system constraint comes from an earlier DP.
- Write each [essential FR](graph/nodes/essential-fr.md) at the first level, before you select a solution. Ask a person to confirm it ([person approval](graph/nodes/human-gate.md)). Write each [derived FR](graph/nodes/derived-fr.md) below the DP that gives rise to it.

## Axiom 1: keep the FRs independent

Put the FRs in rows and the DPs in columns in the [design matrix](graph/nodes/design-matrix.md).
Mark `X` if a change to the DP can move the FR out of range. Mark `0` otherwise.

| Form | Class | Meaning |
|------|-------|---------|
| Diagonal | [uncoupled design](graph/nodes/uncoupled-design.md) | Each DP sets its own FR. Any order works. Permitted. |
| Triangular | [decoupled design](graph/nodes/decoupled-design.md) | Independent when you set the DPs in one fixed order. Permitted when you record the order. |
| Anything else | [coupled design](graph/nodes/coupled-design.md) | Setting one FR changes another. Breaks the axiom. |

If there are fewer DPs than FRs, the design is always coupled ([Theorem 1](graph/nodes/theorem-1-insufficient-dps.md)).
If there are more DPs than FRs, the result is a [redundant design](graph/nodes/redundant-design.md).
If the counts are equal and the FRs are independent, the result is an [ideal design](graph/nodes/ideal-design.md).

## Axiom 2: minimize information content

For each FR, compare the design range with the candidate's [system range](graph/nodes/system-range.md).
The probability `P` of success is the share of the system range inside the design range.
Calculate the [information content](graph/nodes/information-content.md) as `I = log2(1 / P)` bits. Add the bits for independent FRs.
Of the designs that obey Axiom 1, select the one with the fewest bits.
If the ranges do not overlap, the design has infinite bits and cannot work.

## Zigzagging

[Zigzag](graph/nodes/zigzagging.md) between the domains.
At each level, select the DPs for the FRs and check the design matrix. Then write the derived FRs for the next level.

## Writing rules for answers

Use strict ASD-STE100: active voice, simple tenses, short sentences, and no em dashes.
Use [GLOSSARY.md](GLOSSARY.md) for permitted Axiomatic Design terms.
Answer first in the person's words. Include `FR`, `DP`, and `bits` only if the person uses them or needs them to check the work.
Put the design matrix, tool output, or full record below the answer or in the requested file.

For a question about the person's design, give evidence from their files.
Cite slides or pages only for questions about the theory.
Distinguish sources from our notes on software (`bridge` type).
Say when the sources give no answer.

## Tool

Run `python3 tools/adx.py` next to this file:

- `matrix`: classify a design matrix and find the DP sequence.
- `info`: calculate information content in bits.
- `frlint`: check FR statements for missing bounds or hidden solutions.
- `stelint`: check Markdown files against ASD-STE100 rules.
- `glossary`: check `GLOSSARY.md` anchors, citations, and ASD-STE100 rules.
- `graph search <words>` and `graph neighbors <id>`: query the knowledge graph.
