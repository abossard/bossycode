---
id: derived-fr
type: concept
title: Derived FR
summary: A derived FR sits below the first level. It comes from the DP above it. That solution and its system constraints shape the derived FR.
sources: homay-2026 p3 p6 p7 p8 p9 p10
skills: axiomatic-decompose
---

A derived FR is any FR that is not an [essential FR](essential-fr.md). The paper gives the reason for the name. A selected "how" creates a derived FR when it meets an essential FR (page 3).

Derived FRs come from [zigzagging](zigzagging.md). The designer selects a [design parameter](design-parameter.md) for an FR. The designer then goes back, or "zags", to the functional domain. The designer asks what that DP must do. The answers become the next-level FRs. In the paper's Figure 2, FR1.1 and FR1.2 come from the pair FR1 and DP1.

Three things follow in the paper:

- **A derived FR is solution-contingent.** The solution space and the needs shape it. The selected DPs shape its form.
- **It carries system constraints.** Selected DPs bring [system constraints](system-constraint.md). Derived FRs take in those constraints (pages 9 and 10).
- **It uses more knowledge.** A derived FR uses all the [design knowledge](design-knowledge.md) at its level. An essential FR uses only knowledge of what the customer wants.

A change to a high-level DP changes the derived FRs below it. The change does not alter the essential FRs ([ontological asymmetry](ontological-asymmetry.md)).

The paper concludes that a derived FR cannot stay fully [solution-neutral](solution-neutral.md). It gives one exception. The design can stay effectively uncoupled across levels. Higher-level DPs can also leave the next FRs without new limits or changes (page 9).

The paper also says that language models can help with DPs and derived FRs ([limits of LLMs](llm-limits.md)).

## Links

- is-a: [functional requirement](functional-requirement.md)
- contrasts-with: [essential FR](essential-fr.md)
- requires: [zigzagging](zigzagging.md), [design parameter](design-parameter.md), [system constraint](system-constraint.md)
