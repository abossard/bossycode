---
id: theorem-1-insufficient-dps
type: theorem
title: Theorem 1: too few DPs give a coupled design
summary: With fewer DPs than FRs, a design always becomes coupled. The deck calls this count error the first common mistake.
sources: suh-ch10 s50 s52 s71 s81
skills: axiomatic-decompose axiomatic-review
---

Slide 71 gives the first of three cases: "Case 1: Number of DPs < Number of FRs: Coupled Design". It states: "When the number of design parameters is less than the number of functional requirements, we always have a coupled design. This is stated as Theorem 1."

The deck gives no proof. The smallest example shows why: two FRs and one DP give the [design matrix](design-matrix.md) two rows and one column.

|     | DP1 |
|-----|-----|
| FR1 | X   |
| FR2 | X   |

A change to DP1 changes the two FRs. You cannot adjust one without changing the other.

Slide 81 names the same thing as mistake i of the [common mistakes](common-mistakes.md): "Coupling Due to Insufficient Number of DPs (Theorem 1)".

In the [tube bending example](ex-tube-bending.md), slide 50 states two FRs and asks: "Given that we have two FRs, how many DPs do we need?" Slide 52 gives two DPs, one for each FR.

The count of DPs gives three cases in all (slides 71 and 72):

| DPs compared with FRs | Design |
|-----------------------|--------|
| fewer | always [coupled](coupled-design.md), by this theorem |
| more | [redundant](redundant-design.md) |
| equal | [ideal](ideal-design.md), provided that independence holds |

Count the FRs and DPs first. Aim for one DP per FR.

## Links

- is-a: [theorem](axiom-corollary-theorem.md)
- leads-to: [coupled design](coupled-design.md)
- part-of: [common mistakes](common-mistakes.md)
- contrasts-with: [redundant design](redundant-design.md), [ideal design](ideal-design.md)
