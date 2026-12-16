---
id: coupling-shrinks-design-range
type: claim
title: Coupling shrinks the design range
summary: The deck states that coupling decreases the design range and robustness. Each off-diagonal matrix element takes part of the FR variation.
sources: suh-ch10 s20-s22
---

The title of slide 22 states the claim: "Coupling decreases the design range and thus robustness!!" Three slides explain why.

Slide 20 notes that most engineered systems must meet many FRs at each level. It states that "the relationship between the FRs determines how difficult it will be to satisfy the FRs within the desired certainty and thus complexity."

Slide 21 shows the problem: "If FRs are not independent from each other, the following situation may exist." In the first plot, the system range of FR1 partly overlaps its design range. An arrow shows a shift toward that range. In the second plot, the system range of FR2 lies outside its design range. An arrow shows a shift farther away. One change helps FR1 and makes FR2 harder to meet.

Slide 22 gives the formulas for three FRs:

```
Uncoupled                  Decoupled
ΔDP1 = ΔFR1 / A11          ΔDP1 = ΔFR1 / A11
ΔDP2 = ΔFR2 / A22          ΔDP2 = (ΔFR2 − |A21·ΔDP1|) / A22
ΔDP3 = ΔFR3 / A33          ΔDP3 = (ΔFR3 − |A31·ΔDP1| − |A32·ΔDP2|) / A33
```

The slide does not explain the formulas. In the context of the title, ΔFR is the permitted variation in an FR, and ΔDP is the permitted variation in its DP. In the [uncoupled design](uncoupled-design.md), DP2 can use the full allowance for FR2. In the [decoupled design](decoupled-design.md), DP1 uses |A21·ΔDP1| of that allowance. DP2 can use only what remains. Each nonzero element off the diagonal reduces the allowance.

A decoupled design obeys the [Independence Axiom](independence-axiom.md) but permits less variation. An uncoupled design is more robust. More nonzero elements off the diagonal leave less room for variation, so the designer can select a design with fewer of them.

![Adjusting for FR1 moves the system range of FR2 away from its design range](../../visuals/coupling-range.svg)

## Links

- supports: [Independence Axiom](independence-axiom.md)
- requires: [design range](design-range.md), [design matrix](design-matrix.md)
- leads-to: [complexity](complexity.md)
