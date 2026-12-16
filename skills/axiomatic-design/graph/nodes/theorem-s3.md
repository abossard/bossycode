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

The paper paraphrases the theorem. It does not quote Suh's statement or give the proof. The deck does not mention it.

**Where the paper uses it.** The theorem closes the section on [essential FRs](essential-fr.md). Use the [non-substitutability test](non-substitutability-test.md) to help select them. [Zigzagging](zigzagging.md) gives a correct decomposition only if the essential FRs are correct.

**What it means for the order of work.** Each [derived FR](derived-fr.md) follows from an essential FR and the selected DP. An error in the essential FR leads to errors throughout its branch. The paper gives no repair steps. The theorem implies that you must return to [problem formulation](problem-formulation.md), correct the FR, and decompose again.

The theorem gives the same direction for errors that the paper gives for coupling at the first level ([ontological asymmetry](ontological-asymmetry.md)). The deck warns about a related mistake: [concentrating on symptoms rather than the cause](mistake-symptoms-not-cause.md).

## Links

- supports: [ontological asymmetry](ontological-asymmetry.md)
- requires: [essential FR](essential-fr.md)
