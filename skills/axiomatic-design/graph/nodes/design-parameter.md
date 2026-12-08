---
id: design-parameter
type: concept
title: Design parameter (DP)
summary: A design parameter states how a design meets an FR. DPs are the key physical variables in the physical domain. They show the selected design solution.
sources: suh-ch10 s7 s14 s52 s59; homay-2026 p3
skills: axiomatic-decompose axiomatic-review
---

Slide 7 gives the deck's definition: "Design parameters (DPs) are the key physical (or other equivalent terms in the case of software design, etc.) variables in the physical domain that characterize the design that satisfies the specified FRs."

Slide 14 gives the short form. It uses "how" for a DP and calls DPs the "key physical variables that characterize design solution."

A designer selects DPs. One set of [functional requirements](functional-requirement.md) can have more than one DP set. The paper calls each set a candidate design (page 3). The two axioms check the selection. The [Independence Axiom](independence-axiom.md) uses the [design matrix](design-matrix.md), which shows each DP-FR link. The [Information Axiom](information-axiom.md) uses the probability of success.

The number of DPs matters as well:

| DPs compared with FRs | Result |
|-----------------------|--------|
| fewer | always a coupled design, by [Theorem 1](theorem-1-insufficient-dps.md) |
| more | a [redundant design](redundant-design.md) |
| equal | an [ideal design](ideal-design.md), when independence holds |

The deck's examples show the form that a DP takes. In the [tube bending machine](ex-tube-bending.md), DP1 is the differential rotation of the bending rollers. DP2 is the profile of the roller grooves (slide 52). In the [refrigerator](ex-refrigerator.md), DP1 is the freezer section and DP2 is the chiller section (slide 59).

A DP then becomes the what of the process domain. [process variables](process-variable.md) make the DP in that domain. The definition includes "other equivalent terms" for software. Refer to [the software reading](sw-domains.md).

## Links

- part-of: [four domains](four-domains.md)
- maps-to: [process variable](process-variable.md)
- requires: [functional requirement](functional-requirement.md)
