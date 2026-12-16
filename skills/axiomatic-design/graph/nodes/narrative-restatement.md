---
id: narrative-restatement
type: pitfall
title: Pitfall: one coarse FR that repeats the customer's story
summary: Too much abstract thinking can leave one FR that restates the customer's story. Split the need into independent functions at the right level.
sources: homay-2026 p11
skills: axiomatic-formulate
---

Abstract thinking helps problem formulation. But too much abstraction in the functional domain "could hinder the decomposition of business needs into independent essential FRs and instead produce an overly coarse single FR that merely restates the business narrative or mixes the 'what' with the 'how' in terms of the business domain vs functional domain." (page 11)

Instead of repeating the [customer attributes](customer-attribute.md), split them into independent FRs at the right level. Leave details for later.

**The paper's example.** The customer needs a flying object. Split this need into essential FRs, for example lift, thrust, and maneuver. The paper says that these FRs "can explain the 'how' in terms of the 'what' in the business domain". Refer to [flying object](ex-flying-object.md).

**How to notice it.** Check whether the FR list has only one entry or uses the same words as the customer. This check is ours. The paper gives the example but no test.

The opposite error adds too much detail: [premature detail](premature-detail.md). The graph calls the correct level [right level of abstraction](abstraction-level.md).

## Links

- contrasts-with: [premature detail](premature-detail.md)
