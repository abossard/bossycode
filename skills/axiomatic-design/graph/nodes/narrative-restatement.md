---
id: narrative-restatement
type: pitfall
title: Pitfall: one coarse FR that repeats the customer's story
summary: Too much abstract thinking can leave one FR that restates the customer's story. Split the need into independent functions at the right level.
sources: homay-2026 p11
skills: axiomatic-formulate
---

Abstract thinking helps problem formulation, but it can go too far. The paper gives the result on page 11: pushing abstraction too far in the functional domain "could hinder the decomposition of business needs into independent essential FRs and instead produce an overly coarse single FR that merely restates the business narrative or mixes the 'what' with the 'how' in terms of the business domain vs functional domain."

The paper then states the designer's task. Do not restate the [customer attributes](customer-attribute.md). Split them into independent FRs at the correct level, and keep details for later stages.

**The paper's example.** The customer needs a flying object. Do not restate this need in the functional domain. Split it into essential FRs, for example lift, thrust, and maneuver. The paper says that these FRs "can explain the 'how' in terms of the 'what' in the business domain". Refer to [flying object](ex-flying-object.md).

**How to notice it.** The FR list has one entry, or its entries use the customer's sentences. This check uses our wording. The paper gives the pitfall and example, but it gives no test.

The opposite error adds too much detail: [premature detail](premature-detail.md). The graph calls the correct level [right level of abstraction](abstraction-level.md).

## Links

- contrasts-with: [premature detail](premature-detail.md)
