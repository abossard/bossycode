---
id: human-gate
type: bridge
title: The human gate at the essential FRs
summary: An agent recommends essential FRs. A person confirms them before decomposition. The paper says that this step needs abduction and that lower levels cannot repair its errors.
sources: bridge; homay-2026 p9 p10 p12
skills: axiomatic-formulate axiomatic-decompose axiomatic-design
---

This node states our rule. Three facts in the paper support the rule.

- A designer writes [essential FRs](essential-fr.md) by inferring the best explanation of the customer need. The paper says that current language models do this weakly and often miss essential FRs. They help with DPs and derived FRs ([limits of LLMs](llm-limits.md)).
- If the first FRs are wrong, no decision on a lower level can correct the error ([Theorem S3](theorem-s3.md)).
- A change to an essential FR changes every lower level. Nothing below it can change the essential FR back ([ontological asymmetry](ontological-asymmetry.md)).

The whole design pays for a wrong essential FR. The agent has the least skill for writing that FR, so it cannot decide this step alone.

What the agent does:

1. Recommend the essential FRs as candidates. State the need that each FR answers, the test results, and each guess.
2. Put first the questions whose answers can change an FR.
3. Ask the person to confirm or correct the list. Start decomposition after confirmation.

When no person can answer, mark each essential FR `unconfirmed`. Keep the decomposition at one level. Start the report with the list and its open questions.

Below the first level, the balance changes. [Derived FRs](derived-fr.md) follow from selected DPs, and matrix checks use deductive inference. The agent can work there alone and show its evidence.

The rule has two limits. The paper gives an argument with citations, dated 2026-05. It does not measure this skill. A person can write a poor FR, so the rule uses the [tests for an FR](non-substitutability-test.md) and does not replace them.

## Links

- interprets: [limits of LLMs](llm-limits.md), [Theorem S3](theorem-s3.md), [ontological asymmetry](ontological-asymmetry.md), [inference modes](inference-modes.md)
- requires: [problem formulation](problem-formulation.md)
