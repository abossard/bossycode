---
id: how-in-what
type: pitfall
title: Pitfall: a design choice inside an FR
summary: The FR "receive a call over electromagnetic waves" names a selected means. It limits the solution space too early and hides the general FR.
sources: homay-2026 p8 p10
skills: axiomatic-formulate axiomatic-review
---

An essential FR must state what the system must get, not how it gets it. The paper states the cost of breaking this rule: it "introduces premature design decisions and undermines the axiomatic design process from the outset" (page 8).

**The paper's example.** A designer wants to design a mobile phone and rewrites the essential FRs of a phone:

| Written | Should be |
|---------|-----------|
| Receive a call over electromagnetic waves | Receive a call |
| Make a call over electromagnetic waves | Make a call |

The transmission medium is a contingent design selection. It belongs to the physical domain as a [design parameter](design-parameter.md). The paper lists four problems when the FR includes that selection (page 10):

- The statement puts a design selection in the functional domain.
- It limits the solution space too early.
- It puts more than one FR in one statement, which breaks the independence of the FRs ([compound FR](compound-fr.md)).
- It hides the general essential FRs that set the phone and the mobile phone.

The paper adds that a language model can easily reproduce this kind of poor formulation ([limits of LLMs](llm-limits.md)).

**How to notice it.** Read the FR and look for a means, a medium, a technology, a component, or a method. Ask whether another means can meet the same need. If the answer is yes, the first means is a DP and stays out of the FR. This check restates the paper's rule that FRs are [solution-neutral](solution-neutral.md).

Refer to [phone](ex-phone.md) for the whole example.

## Links

- violates: [solution-neutral](solution-neutral.md)
- leads-to: [compound FR](compound-fr.md)
- contrasts-with: [design parameter](design-parameter.md)
