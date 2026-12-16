---
id: common-mistakes
type: pitfall
title: Common mistakes made by designers
summary: The deck closes with five mistakes. They cover too few DPs, a missed decoupled design, too many DPs, no robust design, and work on symptoms instead of FRs.
sources: suh-ch10 s81
skills: axiomatic-review
---

The final slide, "1.8 Common Mistakes Made by Designers", lists five mistakes. The linked notes give the related facts from the deck.

| No. | Wording of slide 81 | Node |
|-----|---------------------|------|
| i | "Coupling Due to Insufficient Number of DPs (Theorem 1)" | [Theorem 1](theorem-1-insufficient-dps.md) |
| ii | "Not Recognizing a Decoupled Design" | [not recognizing a decoupled design](mistake-unrecognized-decoupled.md) |
| iii | "Having more DPs than the number of FRs" | [more DPs than FRs](mistake-excess-dps.md) |
| iv | "Not creating a robust design -- not minimizing the information content through elimination of bias and reduction of variance" | [no robust design](mistake-not-robust.md) |
| v | "Concentrating on Symptoms rather than Cause -- Importance of Establishing and Concentrating on FR" | [symptoms instead of cause](mistake-symptoms-not-cause.md) |

The five fall into three groups:

- Mistakes i, ii and iii concern the [Independence Axiom](independence-axiom.md). Two concern the number of DPs. One concerns how to read the [design matrix](design-matrix.md).
- Mistake iv concerns the [Information Axiom](information-axiom.md).
- Mistake v concerns the [functional requirements](functional-requirement.md).

The paper gives more examples of mistake v when designers write the first FRs: [premature detail](premature-detail.md), [how in what](how-in-what.md), [compound FR](compound-fr.md), [narrative restatement](narrative-restatement.md) and [FRs from user requirements](frs-from-user-requirements.md).

Use the five mistakes as checks. Compare the number of DPs with the number of FRs. Try a different order for the matrix. Find DPs that no FR needs. Compare the system range with the design range. Match each reported problem to one FR.

## Links

- part-of: [Axiomatic Design](axiomatic-design.md)
- requires: [design matrix](design-matrix.md)
