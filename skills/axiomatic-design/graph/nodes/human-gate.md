---
id: human-gate
type: bridge
title: The human gate at the essential FRs
summary: An agent recommends essential FRs. A person confirms them before decomposition. The paper says that this step needs abduction and that lower levels cannot repair its errors.
sources: bridge; homay-2026 p9 p10 p12
skills: axiomatic-formulate axiomatic-decompose axiomatic-design
---

Our rule: a person confirms the essential FRs. The paper gives three reasons:

- A designer infers [essential FRs](essential-fr.md) from the best explanation of the customer need. The paper says that current language models often miss essential FRs but can help with DPs and derived FRs ([limits of LLMs](llm-limits.md)).
- If the first FRs are wrong, no decision on a lower level can correct the error ([Theorem S3](theorem-s3.md)).
- A change to an essential FR changes every lower level. A change below cannot alter the essential FR ([ontological asymmetry](ontological-asymmetry.md)).

An error in an essential FR can change the whole design. The agent is least reliable at this step, so it does not decide alone.

What the agent does:

1. Recommend the essential FRs. For each FR, state the need, the test results, and each guess.
2. Ask the questions that can change an FR first.
3. Ask the person to confirm or correct the list. Start decomposition after confirmation.

When no person can answer, mark each essential FR `unconfirmed`. Keep the decomposition at one level. Start the report with the list and its open questions.

Below the first level, [derived FRs](derived-fr.md) follow from the selected DPs. Matrix checks use deduction. The agent can do this work alone and show its evidence.

The paper gives a cited argument dated 2026-05, not a measure of this skill. A person can also write a poor FR. Confirmation does not replace the [tests for an FR](non-substitutability-test.md).

## Links

- interprets: [limits of LLMs](llm-limits.md), [Theorem S3](theorem-s3.md), [ontological asymmetry](ontological-asymmetry.md), [inference modes](inference-modes.md)
- requires: [problem formulation](problem-formulation.md)
