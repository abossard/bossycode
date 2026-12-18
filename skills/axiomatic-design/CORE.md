# Axiomatic Design on one page

This page gives the main concepts. The [glossary](GLOSSARY.md) gives the terms. The [graph](graph/MAP.md) gives reading paths to the sources.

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

- An **FR** states one function and its [design range](graph/nodes/design-range.md). Each level has the smallest set of independent FRs.
- A **DP** is what the design uses to meet one **FR**.
- A [constraint](graph/nodes/constraint.md) limits which solutions you can use. It has no DP. An input constraint comes with the task. A system constraint comes from an earlier DP.
- An [essential FR](graph/nodes/essential-fr.md) comes from the need. A [derived FR](graph/nodes/derived-fr.md) comes from a design choice at a higher level.

## Axiom 1: keep the FRs independent

The [design matrix](graph/nodes/design-matrix.md) shows how changes to each DP can move each FR out of range.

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

[Zigzagging](graph/nodes/zigzagging.md) alternates between requirements and solutions. The DPs at one level give rise to the requirements at the next level.
