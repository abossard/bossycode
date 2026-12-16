---
id: mistake-symptoms-not-cause
type: pitfall
title: Mistake v: symptoms instead of cause
summary: The designer looks at symptoms instead of causes. The deck says to set the FRs and use them to judge the design.
sources: suh-ch10 s23 s81; homay-2026 p9
skills: axiomatic-review axiomatic-formulate
---

Slide 81 lists the mistake as "Concentrating on Symptoms rather than Cause -- Importance of Establishing and Concentrating on FR".

The deck gives no other explanation here. Its advice is to state the [functional requirements](functional-requirement.md) first, then identify the FR behind each problem.

The [electrical connector](ex-electrical-connector.md) shows this approach. Slide 23 asks: "What is wrong with conventional connectors?" Instead of listing defects, it identifies the problem with the FRs: "It violates the Independence Axiom ... It is a coupled design."

The paper gives a reason to start with the FRs. If the first-level FRs are incorrect, "the error cannot be rectified through lower-level design decisions" (page 9). This is [Theorem S3](theorem-s3.md). Fixing symptoms at lower levels cannot fix an incorrect FR at the top.

Refer to [problem formulation](problem-formulation.md) to write the top FRs.

**Check.** For each reported problem, name the FR that the design does not meet. If you cannot name an FR, you still need to set the FRs.

## Links

- part-of: [common mistakes](common-mistakes.md)
- requires: [functional requirement](functional-requirement.md)
