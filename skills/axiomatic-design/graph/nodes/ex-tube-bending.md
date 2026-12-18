---
id: ex-tube-bending
type: example
title: Example: shaping of hydraulic tubes
summary: Roller rotation bends the tube. The grooves keep its cross-section circular.
sources: suh-ch10 s49-s52
---

The task is to bend titanium hydraulic tubes. Slide 49 gives two needs. Slide 52 shows what the designer selected for each one.

| Need | Design choice |
|------|---------------|
| Bend the tube to the specified curves | Rollers that turn at different speeds |
| Keep the tube's cross-section circular | Groove profiles |

Slides 51 and 52 show the machine. The tube passes between two sets of grooved rollers. In each set, the rollers turn in opposite directions. The first set stays fixed, and its two rollers turn at the same speed. The second set can swing about a pivot axis, and its two rollers turn at different speeds.

The deck shows no design matrix for this case. It refers to Example 1.6 of Suh 2001.

The deck later gives the rule: a design with fewer DPs than FRs is always coupled ([Theorem 1](theorem-1-insufficient-dps.md)). Equal counts can give an [ideal design](ideal-design.md) if the FRs stay independent.

## Source notation

Slide 50 asks: "Given that we have two FRs, how many DPs do we need?"

| Need | Label | Design choice | Label |
|------|-------|---------------|-------|
| Bend the tube to the specified curves | FR1 | Rollers that turn at different speeds | DP1 |
| Keep the tube's cross-section circular | FR2 | Groove profiles | DP2 |

## Links

- illustrates: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [Theorem 1](theorem-1-insufficient-dps.md)
