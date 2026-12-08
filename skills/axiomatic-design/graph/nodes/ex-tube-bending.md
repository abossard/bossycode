---
id: ex-tube-bending
type: example
title: Example: shaping of hydraulic tubes
summary: A tube-bending machine has two FRs and needs two DPs. Roller rotation bends the tube, and the groove profile keeps the cross-section circular.
sources: suh-ch10 s49-s52
---

The task is to design a machine and process that bend hydraulic tubes made of titanium. Slide 49 lists the FRs:

- FR1: bend a titanium tube to prescribed curvatures.
- FR2: keep the circular cross-section of the bent tube.

Slide 50 then asks: "Given that we have two FRs, how many DPs do we need?" The deck answers by showing a design with two DPs (slide 52):

- DP1: differential rotation of the bending rollers to bend the tube.
- DP2: the profile of the grooves on the periphery of the bending rollers.

Slides 51 and 52 draw the apparatus. The tube passes between two sets of counter-rotating grooved rollers. The first set stays fixed, and its two rollers turn at the same speed. The second set can swing about a pivot axis, and its two rollers turn at different speeds. The speed difference bends the tube, so the deck assigns DP1 to FR1. The groove profile, DP2, keeps the cross-section circular for FR2.

The deck does not write the design matrix for this case. It points to Example 1.6 of Suh 2001.

The case prepares a rule that the deck states later. A design with fewer DPs than FRs is always coupled ([Theorem 1](theorem-1-insufficient-dps.md)). Equal counts can give an [ideal design](ideal-design.md) when the FRs stay independent.

## Links

- illustrates: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [Theorem 1](theorem-1-insufficient-dps.md)
