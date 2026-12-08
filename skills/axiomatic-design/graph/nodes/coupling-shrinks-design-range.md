---
id: coupling-shrinks-design-range
type: claim
title: Coupling shrinks the design range
summary: The deck states that coupling decreases the design range and robustness. Each off-diagonal matrix element takes part of the FR variation.
sources: suh-ch10 s20-s22
---

The claim is the title of slide 22: "Coupling decreases the design range and thus robustness!!" The deck builds it up over three slides.

Slide 20 sets the scene. Most engineered systems must meet many FRs at each level, and "the relationship between the FRs determines how difficult it will be to satisfy the FRs within the desired certainty and thus complexity."

Slide 21 shows the problem: "If FRs are not independent from each other, the following situation may exist." It draws two plots. The system range of FR1 partly overlaps its design range, and an arrow moves it toward the range. The system range of FR2 lies outside its design range, and an arrow moves it farther away. A change that helps FR1 harms FR2.

Slide 22 gives the formulas for three FRs:

```
Uncoupled                  Decoupled
ΔDP1 = ΔFR1 / A11          ΔDP1 = ΔFR1 / A11
ΔDP2 = ΔFR2 / A22          ΔDP2 = (ΔFR2 − |A21·ΔDP1|) / A22
ΔDP3 = ΔFR3 / A33          ΔDP3 = (ΔFR3 − |A31·ΔDP1| − |A32·ΔDP2|) / A33
```

The slide prints the formulas without comment. The title links ΔFR to the variation that an FR can have. ΔDP then names the variation that its DP can have. In the [uncoupled design](uncoupled-design.md), DP2 gets the full FR2 allowance. In the [decoupled design](decoupled-design.md), DP1 uses the part |A21·ΔDP1|, and DP2 gets the rest. Each element off the diagonal takes another part.

The formulas support two conclusions. A decoupled design obeys the [Independence Axiom](independence-axiom.md) but still loses this room. An uncoupled design stays more robust. More off-diagonal elements leave less room, so the designer can select a design with fewer elements.

![Adjusting for FR1 moves the system range of FR2 away from its design range](../../visuals/coupling-range.svg)

## Links

- supports: [Independence Axiom](independence-axiom.md)
- requires: [design range](design-range.md), [design matrix](design-matrix.md)
- leads-to: [complexity](complexity.md)
