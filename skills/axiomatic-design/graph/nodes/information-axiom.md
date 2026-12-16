---
id: information-axiom
type: axiom
title: Information Axiom (Axiom 2)
summary: Minimize the information content of the design. Among designs that obey the Independence Axiom, the best design gives the highest probability of success for its FRs.
sources: suh-ch10 s8 s15 s73 s81; homay-2026 p3
skills: axiomatic-select
---

The second axiom reads: "Minimize the information content of the design." (slide 8)

[Information content](information-content.md) comes from the probability P that a design meets an FR (slide 73):

```
I = log2(1/P) = −log2 P
```

A design that always meets its FR has P = 1 and zero information content. The lower the chance of success, the higher the information content. The axiom "chooses the best design (i.e., the design with the highest probability of success) among candidate designs (i.e., sets of DPs)" (page 3).

Use two ranges to find P for each FR. The [design range](design-range.md) gives the permitted values. The [system range](system-range.md) gives the spread of values from the selected design. Their overlap is the [common range](common-range.md). Its share of the system range equals P.

The deck names two ways to lower the information content: "elimination of bias and reduction of variance" (slide 81). Refer to [bias and variance](bias-and-variance.md) and [robust design](robust-design.md).

Apply this axiom after the [Independence Axiom](independence-axiom.md). The first axiom rules out designs that fail. The second ranks the rest.

The deck's [buying a house](ex-buying-a-house.md) example checks three towns against four FRs and gives the total in bits for each town. For software, refer to [information content in software](sw-information-content.md).

## Links

- is-a: [axiom](axiom-corollary-theorem.md)
- judged-by: [information content](information-content.md)
- requires: [design range](design-range.md), [system range](system-range.md)
- contrasts-with: [Independence Axiom](independence-axiom.md)
- part-of: [Axiomatic Design](axiomatic-design.md)
