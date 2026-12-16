---
id: essential-fr
type: concept
title: Essential FR
summary: An essential FR comes directly from customer needs and input constraints. It is solution-neutral, non-substitutable, and part of a minimum independent set.
sources: homay-2026 p3 p7 p8 p12
skills: axiomatic-formulate
---

The paper calls the first-level FRs essential FRs "because this term better conveys their foundational role" (page 3). Each other FR is a [derived FR](derived-fr.md).

The paper gives four properties:

- **It comes from the needs.** Use customer needs and [input constraints](input-constraint.md) to write it before making any design decision. The paper uses KW for knowledge of what the customer wants ([design knowledge](design-knowledge.md)).
- **It is solution-neutral.** It states the function "before any commitment to a physical embodiment" (page 8). Refer to [solution-neutral](solution-neutral.md).
- **It has no substitute.** If you remove or replace it, you get a different type of system ([non-substitutability test](non-substitutability-test.md)).
- **It belongs to a minimum set.** The essential FRs form the smallest independent set that covers the customer needs.

The essential FRs form the top level of the [FR and DP hierarchy](fr-dp-hierarchy.md). They set the design boundary in the functional domain and determine which DPs the designer can use at the first level. Apply the [Independence Axiom](independence-axiom.md) at this level first. The essential FRs do not change between designs if the customer needs do not change (page 12). The paper calls this ontological priority. Refer to [ontological asymmetry](ontological-asymmetry.md).

The paper argues that designers get the same essential FRs from the same needs and constraints ([designer invariance](designer-invariance.md)).

![Essential FRs emerge from the business domain and are decomposed into derived FRs](../../visuals/essential-fr-emergence.svg)

## Links

- is-a: [functional requirement](functional-requirement.md)
- contrasts-with: [derived FR](derived-fr.md)
- judged-by: [non-substitutability test](non-substitutability-test.md), [solution-neutral](solution-neutral.md), [abstraction level](abstraction-level.md)
- requires: [customer attribute](customer-attribute.md), [acceptance of essential FRs](fr-acceptance.md)
