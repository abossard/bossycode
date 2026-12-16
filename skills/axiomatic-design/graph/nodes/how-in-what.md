---
id: how-in-what
type: pitfall
title: Pitfall: a design choice inside an FR
summary: The FR "receive a call over electromagnetic waves" names a selected means. It limits the solution space too early and hides the general FR.
sources: homay-2026 p8 p10
skills: axiomatic-formulate axiomatic-review
---

An essential FR states what the system must do, not how. Mixing the two "introduces premature design decisions and undermines the axiomatic design process from the outset" (page 8).

**The paper's example.** A designer rewrites the essential FRs of a phone for a mobile phone:

| Written | Should be |
|---------|-----------|
| Receive a call over electromagnetic waves | Receive a call |
| Make a call over electromagnetic waves | Make a call |

The transmission medium is a design choice. It belongs in the physical domain as a [design parameter](design-parameter.md). The paper lists four problems with including that choice in the FR (page 10):

- The statement puts a design selection in the functional domain.
- It limits the solution space too early.
- It puts more than one FR in one statement, which breaks the independence of the FRs ([compound FR](compound-fr.md)).
- It hides the essential FRs that a phone and a mobile phone have in common.

The paper adds that a language model can easily reproduce this kind of poor formulation ([limits of LLMs](llm-limits.md)).

**How to notice it.** Look for a means, medium, technology, component, or method in the FR. Can another means meet the same need? If so, treat the first means as a DP. This check applies the paper's rule that FRs are [solution-neutral](solution-neutral.md).

Refer to [phone](ex-phone.md) for the whole example.

## Links

- violates: [solution-neutral](solution-neutral.md)
- leads-to: [compound FR](compound-fr.md)
- contrasts-with: [design parameter](design-parameter.md)
