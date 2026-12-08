---
id: theorem-1-insufficient-dps
type: theorem
title: Theorem 1: too few DPs give a coupled design
summary: With fewer DPs than FRs, a design always becomes coupled. The deck calls this count error the first common mistake.
sources: suh-ch10 s50 s52 s71 s81
skills: axiomatic-decompose axiomatic-review
---

Slide 71 gives the theorem as the first of three cases. The heading states: "Case 1: Number of DPs < Number of FRs: Coupled Design". The text reads: "When the number of design parameters is less than the number of functional requirements, we always have a coupled design. This is stated as Theorem 1."

The deck gives no proof. The [design matrix](design-matrix.md) shows the reason in the smallest case. With two FRs and one DP, the matrix has two rows and one column:

|     | DP1 |
|-----|-----|
| FR1 | X   |
| FR2 | X   |

Every DP1 change moves the two FRs. The designer cannot set one FR without moving the other.

Slide 81 names the same thing as mistake i of the [common mistakes](common-mistakes.md): "Coupling Due to Insufficient Number of DPs (Theorem 1)".

The deck turns the theorem into a question in the [tube bending example](ex-tube-bending.md). After stating two FRs, slide 50 asks: "Given that we have two FRs, how many DPs do we need?" Slide 52 answers with two DPs, one for each FR.

The count of DPs gives three cases in all (slides 71 and 72):

| DPs compared with FRs | Design |
|-----------------------|--------|
| fewer | always [coupled](coupled-design.md), by this theorem |
| more | [redundant](redundant-design.md) |
| equal | [ideal](ideal-design.md), provided that independence holds |

Thus, the first design check is a count. Use one DP for each FR.

## Links

- is-a: [theorem](axiom-corollary-theorem.md)
- leads-to: [coupled design](coupled-design.md)
- part-of: [common mistakes](common-mistakes.md)
- contrasts-with: [redundant design](redundant-design.md), [ideal design](ideal-design.md)
