---
id: ex-beverage-can
type: example
title: Example: beverage can
summary: The deck asks how many FRs, parts, and DPs an aluminum beverage can has. The book lists about twelve FRs and DPs for three pieces.
sources: suh-ch10 s9; suh-2001 ex1.3
---

Slide 9 asks three questions about an aluminum can that contains a carbonated drink:

1. How many functional requirements must the can meet?
2. How many physical parts does it have?
3. What are the design parameters, and how many are there?

The deck refers to Example 1.3 of Suh 2001 but gives no answers. The slide follows the two axioms and precedes the design matrix. The reader has the definitions of [functional requirement](functional-requirement.md) and [design parameter](design-parameter.md) but not the matrix.

## From the book (not in the deck)

This account recalls Example 1.3 from Suh 2001. Check the book before you use this account.

The can must meet about twelve FRs. These include containing the pressure of the drink and withstanding a moderate impact from a drop. Other FRs cover stacking, easy access, low aluminum use, and printing on the surface.

The can has three parts: the body, the lid, and the opening tab. To keep the FRs independent, a design needs at least as many DPs as FRs ([Theorem 1](theorem-1-insufficient-dps.md)). The roughly twelve DPs are features of the three parts, such as the thickness of the body wall and the shape of the bottom.

A DP is not the same as a part. One part can provide more than one DP without coupling the FRs.

## Links

- illustrates: [functional requirement](functional-requirement.md), [design parameter](design-parameter.md)
