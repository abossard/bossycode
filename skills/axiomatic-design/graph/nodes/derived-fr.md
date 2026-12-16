---
id: derived-fr
type: concept
title: Derived FR
summary: A derived FR sits below the first level. It comes from the DP above it. That solution and its system constraints shape the derived FR.
sources: homay-2026 p3 p6 p7 p8 p9 p10
skills: axiomatic-decompose
---

A derived FR is any FR that is not an [essential FR](essential-fr.md). It follows from the "how" that the designer selects to meet an essential FR (page 3).

Designers use [zigzagging](zigzagging.md) to find derived FRs. The designer selects a [design parameter](design-parameter.md) for an FR, then returns, or "zags", to the functional domain. What must that DP do? The answers are the FRs at the next level. In Figure 2 of the paper, FR1.1 and FR1.2 come from the pair FR1 and DP1.

The paper gives three properties:

- **A derived FR depends on the solution.** It reflects the possible solutions and the needs. The selected DPs determine its form.
- **It reflects system constraints.** Derived FRs account for the [system constraints](system-constraint.md) that the selected DPs impose (pages 9 and 10).
- **It uses more knowledge.** To write a derived FR, use all the [design knowledge](design-knowledge.md) at that level. To write an essential FR, use only knowledge of what the customer needs.

A change to a high-level DP changes the derived FRs below it. The change does not alter the essential FRs ([ontological asymmetry](ontological-asymmetry.md)).

The paper concludes that a derived FR cannot stay fully [solution-neutral](solution-neutral.md), with one exception. The design can stay effectively uncoupled across levels when higher-level DPs neither add limits to nor change the FRs below them (page 9).

The paper also says that language models can help with DPs and derived FRs ([limits of LLMs](llm-limits.md)).

## Links

- is-a: [functional requirement](functional-requirement.md)
- contrasts-with: [essential FR](essential-fr.md)
- requires: [zigzagging](zigzagging.md), [design parameter](design-parameter.md), [system constraint](system-constraint.md)
