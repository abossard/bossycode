---
id: essential-fr
type: concept
title: Essential FR
summary: An essential FR comes directly from customer needs and input constraints. It is solution-neutral, non-substitutable, and part of a minimum independent set.
sources: homay-2026 p3 p7 p8 p12
skills: axiomatic-formulate
---

The paper calls the first-level FRs essential FRs "because this term better conveys their foundational role" (page 3). Each other FR is a [derived FR](derived-fr.md).

An essential FR has four properties in the paper:

- **It comes from the needs.** The designer writes it directly from customer needs and [input constraints](input-constraint.md) before any design decision. In the paper's notation, KW holds the knowledge of what the customer wants ([design knowledge](design-knowledge.md)).
- **It is solution-neutral.** It states the function "before any commitment to a physical embodiment" (page 8). Refer to [solution-neutral](solution-neutral.md).
- **It has no substitute.** Remove or replace it, and the system becomes a different type of system ([non-substitutability test](non-substitutability-test.md)).
- **It belongs to a minimum set.** The essential FRs form the smallest independent set that covers the customer needs.

The essential FRs sit at the top of the [FR and DP hierarchy](fr-dp-hierarchy.md). They set the design boundary in the functional domain and anchor the [Independence Axiom](independence-axiom.md) at the highest level. They set the DPs that the designer can use at the first level. They stay unchanged across alternative designs while the customer needs stay unchanged (page 12). The paper calls this rank ontological priority. Refer to [ontological asymmetry](ontological-asymmetry.md).

Every designer must write the same essential FRs when the needs and constraints match ([designer invariance](designer-invariance.md)).

![Essential FRs emerge from the business domain and are decomposed into derived FRs](../../visuals/essential-fr-emergence.svg)

## Links

- is-a: [functional requirement](functional-requirement.md)
- contrasts-with: [derived FR](derived-fr.md)
- judged-by: [non-substitutability test](non-substitutability-test.md), [solution-neutral](solution-neutral.md), [abstraction level](abstraction-level.md)
- requires: [customer attribute](customer-attribute.md), [acceptance of essential FRs](fr-acceptance.md)
