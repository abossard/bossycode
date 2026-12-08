# Axiomatic Design on one page

This page summarizes the shared terms of the five axiomatic skills.
Every permitted Axiomatic Design term is in [GLOSSARY.md](GLOSSARY.md).
Each link below opens its note in the [knowledge graph](graph/INDEX.md), with slide and page sources.

## What and how

[Design](graph/nodes/design.md) is the back-and-forth work between what we want to get and how we get it.
The work moves across [four domains](graph/nodes/four-domains.md).
Each domain on the right is the "how" for the domain to its left.

| Domain | Holds | In software ([our reading](graph/nodes/sw-domains.md)) |
|--------|-------|--------------------------------------------------------|
| Customer | [CA](graph/nodes/customer-attribute.md): what the customer wants | A need in the customer's words |
| Functional | [FR](graph/nodes/functional-requirement.md): what the design must do | External behavior with a design range |
| Physical | [DP](graph/nodes/design-parameter.md): what you select for one FR | A module, interface, data structure, algorithm, or setting |
| Process | [PV](graph/nodes/process-variable.md): what makes the DP | Code, pipeline, infrastructure, or owning team |

- An **FR** starts with a verb, holds one function, names no solution, and carries a [design range](graph/nodes/design-range.md). The FRs at one level form a minimum independent set.
- A **DP** is a noun that answers one FR. Give each FR one DP.
- A [constraint](graph/nodes/constraint.md) limits permitted solutions and gets no DP. An input constraint comes with the task. A system constraint comes from an earlier DP.
- An [essential FR](graph/nodes/essential-fr.md) sits on the first level before any solution. A person confirms it ([person approval](graph/nodes/human-gate.md)). A [derived FR](graph/nodes/derived-fr.md) sits on a lower level and comes from a selected DP.

## Axiom 1: keep the FRs independent

Write the [design matrix](graph/nodes/design-matrix.md) with FRs as rows and DPs as columns.
Put an `X` where a change to that DP can push that FR out of its design range, and `0` elsewhere.

| Form | Class | Meaning |
|------|-------|---------|
| Diagonal | [uncoupled design](graph/nodes/uncoupled-design.md) | Each DP sets its own FR. Any order works. Permitted. |
| Triangular | [decoupled design](graph/nodes/decoupled-design.md) | Independent when you set the DPs in one fixed order. Permitted when you record the order. |
| Anything else | [coupled design](graph/nodes/coupled-design.md) | Setting one FR changes another. Breaks the axiom. |

Fewer DPs than FRs always gives a coupled design ([Theorem 1](graph/nodes/theorem-1-insufficient-dps.md)).
More DPs than FRs gives a [redundant design](graph/nodes/redundant-design.md).
Equal counts with independence give an [ideal design](graph/nodes/ideal-design.md).

## Axiom 2: minimize information content

For each FR, compare the design range with the [system range](graph/nodes/system-range.md) that the candidate delivers.
The probability `P` of success is the share of the system range inside the design range.
The [information content](graph/nodes/information-content.md) is `I = log2(1 / P)` bits, summed over independent FRs.
Among designs that obey Axiom 1, the candidate with the fewest bits is best.
Zero overlap gives infinite bits, so the design cannot work.

## Zigzagging

[Zigzag](graph/nodes/zigzagging.md) between the domains.
Select the DPs for one level of FRs, check the design matrix, and then write the next level of derived FRs.
Check the design matrix at every level.

## Writing rules for answers

Write every answer in strict ASD-STE100: active voice, simple tenses, short sentences, and no em dashes.
Use only terms from [GLOSSARY.md](GLOSSARY.md) as Axiomatic Design exceptions.
Lead with the answer in the person's own words.
Keep method terms (`FR`, `DP`, `bits`) out of the primary answer unless the person uses them or needs them to check your work.
Put the design matrix, tool output, or full record after the answer, or in the file that the person asked for.

A person who asks about their own design needs evidence from their own files.
Cite a slide or page only when the person asks about the theory.
When you answer about the theory, keep the sources apart from our software notes (`bridge` type).
When the sources give no answer, tell the person that.

## Tool

Run `python3 tools/adx.py` next to this file:

- `matrix`: classify a design matrix and find the DP sequence.
- `info`: calculate information content in bits.
- `frlint`: check FR statements for missing bounds or hidden solutions.
- `stelint`: check Markdown files against ASD-STE100 rules.
- `glossary`: check `GLOSSARY.md` anchors, citations, and ASD-STE100 rules.
- `graph search <words>` and `graph neighbors <id>`: query the knowledge graph.
