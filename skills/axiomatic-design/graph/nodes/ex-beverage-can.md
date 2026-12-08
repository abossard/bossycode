---
id: ex-beverage-can
type: example
title: Example: beverage can
summary: The deck asks how many FRs, parts, and DPs an aluminum beverage can has. The book lists about twelve FRs and DPs for three pieces.
sources: suh-ch10 s9; suh-2001 ex1.3
---

Slide 9 asks the reader to consider an aluminum beverage can that contains a carbonated drink. The slide asks three questions:

1. How many functional requirements must the can meet?
2. How many physical parts does it have?
3. What are the design parameters, and how many are there?

The deck gives no answer. It points to Example 1.3 of Suh 2001. The slide comes after the two axioms and before the design matrix. The reader then knows only the meanings of [functional requirement](functional-requirement.md) and [design parameter](design-parameter.md).

## From the book (not in the deck)

This text comes from memory of Suh 2001, Example 1.3. Check the book before you use it.

The can must meet about twelve FRs. These include holding drink pressure and withstanding a moderate impact after a drop. Other FRs cover stacking, easy access, low aluminum use, and print on the surface.

The can has only three physical pieces: the body, the lid, and the opening tab. A design must have at least as many DPs as FRs ([Theorem 1](theorem-1-insufficient-dps.md)). Thus, the twelve or so DPs cannot be the three pieces. They are features of the pieces, for example, the body-wall thickness and the bottom shape.

The example shows that a DP differs from a part. One part can hold more than one DP while the FRs stay independent.

## Links

- illustrates: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
