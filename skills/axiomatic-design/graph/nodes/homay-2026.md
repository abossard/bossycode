---
id: homay-2026
type: source
title: Source: Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation" (2026)
summary: This 14-page paper covers problem formulation in Axiomatic Design. It names first-level FRs essential FRs. It says that they stay solution-neutral and that language models find them hard to select.
sources: homay-2026 p1-p14
---

Aydin Homay, Technische Universität Dresden. arXiv:2605.25735v1 [cs.AI], 2026-05-25. The paper has 14 pages and 22 references. This graph uses page numbers `p1` to `p14`.

**The argument in five sentences.**

1. [Problem formulation](problem-formulation.md) moves from customer needs to first-level FRs. The paper calls it the most critical step. The axioms check designs but do not infer these FRs ([inference modes](inference-modes.md)).
2. The paper gives first-level FRs a separate name, [essential FRs](essential-fr.md). It calls all lower FRs [derived FRs](derived-fr.md).
3. Essential FRs come from needs alone. They stay solution-neutral and cannot have a substitute. The paper says that each designer gets the same set ([designer invariance](designer-invariance.md)).
4. Essential FRs shape the DPs and all lower levels. A lower-level change cannot reshape an essential FR. No lower decision can repair a top error or coupling ([ontological asymmetry](ontological-asymmetry.md), [Theorem S3](theorem-s3.md)).
5. A designer finds essential FRs through abstract thinking at the [right level](abstraction-level.md) and abduction. The paper says that current language models do this poorly ([limits of LLMs](llm-limits.md)).

| Pages | Section | Start at |
|-------|---------|----------|
| 1 to 3 | 1 Introduction | [premature detail](premature-detail.md), [treat cancer](ex-treat-cancer.md) |
| 3, 4 | 2 Background: domains, constraints, zigzagging | [four domains](four-domains.md), [constraint](constraint.md), [zigzagging](zigzagging.md) |
| 4 to 6 | 3 Intrinsic difficulty of problem formulation | [inference modes](inference-modes.md), [bidirectional design](bidirectional-design.md), [design knowledge](design-knowledge.md) |
| 7 to 10 | 4 Essential functional requirements | [essential FR](essential-fr.md), [non-substitutability test](non-substitutability-test.md), [solution-neutral](solution-neutral.md), [acceptance](fr-acceptance.md), [creativity](creativity.md) |
| 10 to 12 | 5 Abstract thinking | [abstraction level](abstraction-level.md), [how in the what](how-in-what.md), [flying object](ex-flying-object.md) |
| 12 | 6 What LLMs can and cannot | [limits of LLMs](llm-limits.md) |
| 12, 13 | 7 Conclusion | [ontological asymmetry](ontological-asymmetry.md) |

The paper has two figures: the mapping between the domains ([four domains](fig-four-domains.md)) and the emergence of essential FRs ([figure](fig-essential-fr-emergence.md)).

**Limits.**

- It is a position paper. It uses Suh's three books (1990, 2001, 2005) and examples. It reports no experiment and no study with designers.
- Its claim about language models rests on cited work, not on a test of its own.
- It covers only the first level. Future work will cover decomposition and the effect of essential FRs on modular design.
- Its examples are short. Most examples give a list of FRs without ranges or a design matrix.
- It differs from the deck in wording: "business domain" for the customer domain, and an upper triangle for the decoupled matrix.
