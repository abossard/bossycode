---
id: theorem-s3
type: theorem
title: Theorem S3: a wrong first level cannot be repaired below
summary: If the first-level FRs contain an error, no lower-level design decision can repair it. Correct the FR at the top and decompose again.
sources: homay-2026 p9
skills: axiomatic-formulate
---

The paper cites Theorem S3 from Suh's book on complexity (2005, page 48):

If the designer states first-level FRs incorrectly, lower-level design decisions cannot repair the error.

The paper gives the theorem in these words. It does not quote Suh's own statement or proof. The deck does not mention the theorem.

**Where the paper uses it.** The theorem closes the section on [essential FRs](essential-fr.md). The [non-substitutability test](non-substitutability-test.md) helps the team select them. The theorem states why this work matters. [Zigzagging](zigzagging.md) builds a correct decomposition only from correct essential FRs.

**What it means for the order of work.** Each [derived FR](derived-fr.md) comes from an essential FR and its selected DP. A wrong essential FR places the error in the whole branch below it. The paper gives no repair step. The theorem leaves one route: return to [problem formulation](problem-formulation.md), correct the FR, and decompose again.

For errors, the theorem matches the paper's first-level coupling claim ([ontological asymmetry](ontological-asymmetry.md)). The deck warns about a related common mistake: [concentrating on symptoms rather than the cause](mistake-symptoms-not-cause.md).

## Links

- supports: [ontological asymmetry](ontological-asymmetry.md)
- requires: [essential FR](essential-fr.md)
