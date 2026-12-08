---
id: mistake-symptoms-not-cause
type: pitfall
title: Mistake v: symptoms instead of cause
summary: The designer looks at symptoms instead of causes. The deck says to set the FRs and use them to judge the design.
sources: suh-ch10 s23 s81; homay-2026 p9
skills: axiomatic-review axiomatic-formulate
---

Slide 81 lists the mistake as "Concentrating on Symptoms rather than Cause -- Importance of Establishing and Concentrating on FR".

The deck gives only this line. It compares symptoms with cause, then directs attention to the [functional requirements](functional-requirement.md). The designer has two tasks. First, the designer writes the FRs. Second, the designer judges each problem through its FR.

The deck's own treatment of the [electrical connector](ex-electrical-connector.md) follows this advice. Slide 23 asks: "What is wrong with conventional connectors?" The answer is not a list of defects. It is one statement about the FRs: "It violates the Independence Axiom ... It is a coupled design."

The paper gives the reason for the FR priority. If the first-level FRs are incorrect, "the error cannot be rectified through lower-level design decisions" (page 9). This rule is [Theorem S3](theorem-s3.md). Work on symptoms stays at lower levels, so it cannot repair a top fault.

Refer to [problem formulation](problem-formulation.md) for the work of writing the top FRs.

**Check.** For each reported problem, name the FR that the design does not meet. If you cannot name an FR, you still need to set the FRs.

## Links

- part-of: [common mistakes](common-mistakes.md)
- requires: [functional requirement](functional-requirement.md)
