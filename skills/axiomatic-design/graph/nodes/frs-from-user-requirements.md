---
id: frs-from-user-requirements
type: pitfall
title: Pitfall: FRs taken from user requirements of the system
summary: The paper names a formulation error. A designer writes FRs from requirements for the system instead of from the customer needs.
sources: homay-2026 p3 p4
skills: axiomatic-formulate
---

The paper says that problem formulation is often "executed inadequately (for example, formulating FRs from user requirements of the system rather than from business needs)" (page 4). It cites Pourabbas, Parretti, Rolli, and Pecoraro (2021) for the point. It gives no other detail.

**What the paper says elsewhere that bears on it.**

- The design process starts in the first domain. That domain records the needs as [customer attributes](customer-attribute.md). Figure 1 in the paper calls this domain the business domain (page 3).
- [Problem formulation](problem-formulation.md) is the translation from that domain into the functional domain.
- The translation occurs in a [solution-neutral](solution-neutral.md) environment.

**Our reading.** The clause compares two starting points. Business needs state what the customer wants to get. Requirements for "the system" already name a system. They thus imply a solution before the designer writes the first FR. The paper gives the clause without this interpretation.

## Links

- contrasts-with: [customer attribute](customer-attribute.md)
- violates: [solution-neutral](solution-neutral.md)
