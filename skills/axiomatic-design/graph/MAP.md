# Map: reading paths through the graph

Follow a path to study Axiomatic Design from the two sources.
Read the notes in order. Each note cites its slide or page.
See [GLOSSARY.md](../GLOSSARY.md) for the permitted terms, or open `explorer.html` in a browser.

## The principles in twelve sentences

1. Design relates what we want to achieve to how we achieve it ([design](nodes/design.md)).
2. Design spans four domains: customer, functional, physical, and process. Each domain after the first states the "how" for the one to its left ([four domains](nodes/four-domains.md)).
3. A functional requirement (FR) states what the design must do. Use a minimum set of independent FRs at each level ([functional requirement](nodes/functional-requirement.md)).
4. A design parameter (DP) is the physical variable that meets one FR ([design parameter](nodes/design-parameter.md)).
5. Axiom 1 keeps the FRs independent of each other ([Independence Axiom](nodes/independence-axiom.md)).
6. The design matrix shows how each DP affects each FR. A diagonal matrix is uncoupled. A triangular matrix is decoupled in the correct order. All other forms are coupled ([design matrix](nodes/design-matrix.md)).
7. Axiom 2 calls for the lowest information content, `log2(1 / P)`, where P is the probability of success ([Information Axiom](nodes/information-axiom.md), [information content](nodes/information-content.md)).
8. Probability `P` is the share of the system range inside the design range ([common range](nodes/common-range.md)).
9. When zigzagging between domains, select the parent DP before you write the FRs below it ([zigzagging](nodes/zigzagging.md)).
10. Constraints limit which solutions you can use. They do not need to be independent ([constraint](nodes/constraint.md)).
11. Write essential FRs directly from customer needs before you select a solution. Decisions at lower levels cannot correct an error in those FRs ([essential FR](nodes/essential-fr.md), [Theorem S3](nodes/theorem-s3.md)).
12. Use deductive inference to check a design against the axioms. To write essential FRs, use induction and abduction. Language models struggle with both ([inference modes](nodes/inference-modes.md), [limits of LLMs](nodes/llm-limits.md)).

## Path 1: the idea in ten minutes

1. [Axiomatic Design](nodes/axiomatic-design.md): goal of the theory.
2. [Design](nodes/design.md): what and how.
3. [The four domains](nodes/four-domains.md), with [its drawing](nodes/fig-four-domains.md).
4. [Functional requirement](nodes/functional-requirement.md) and [design parameter](nodes/design-parameter.md).
5. [Independence Axiom](nodes/independence-axiom.md).
6. [The three forms of the matrix](nodes/fig-matrix-forms.md).
7. [Information Axiom](nodes/information-axiom.md).
8. [Design range, system range, common range](nodes/fig-ranges.md).

Why does a triangular matrix satisfy Axiom 1 while a full matrix fails?

## Path 2: Axiom 1 in depth

1. [Design equation](nodes/design-equation.md) and [design matrix](nodes/design-matrix.md).
2. [Uncoupled](nodes/uncoupled-design.md), [decoupled](nodes/decoupled-design.md), and [coupled](nodes/coupled-design.md).
3. [DP sequence](nodes/dp-sequence.md): the order for a triangular matrix.
4. [Coupling shrinks the design range](nodes/coupling-shrinks-design-range.md), with [its drawing](nodes/fig-coupling-shrinks-range.md).
5. Counting: [Theorem 1](nodes/theorem-1-insufficient-dps.md), [redundant design](nodes/redundant-design.md), and [ideal design](nodes/ideal-design.md).
6. Worked cases: [refrigerator](nodes/ex-refrigerator.md), [tube bending](nodes/ex-tube-bending.md), and [electrical connector](nodes/ex-electrical-connector.md).
7. [The five common mistakes](nodes/common-mistakes.md).

Reorder the matrix for the refrigerator freezer by hand. Compare your result with `python3 ../tools/adx.py matrix nodes/ex-refrigerator.md`.

## Path 3: Axiom 2 in depth

1. [Design range](nodes/design-range.md), [system range](nodes/system-range.md), and [common range](nodes/common-range.md).
2. [Information content](nodes/information-content.md).
3. [Bias and variance](nodes/bias-and-variance.md) and [robust design](nodes/robust-design.md).
4. Worked cases: [buying a house](nodes/ex-buying-a-house.md) with [its drawing](nodes/fig-house-ranges.md), then [the van seat](nodes/ex-van-seat.md).

Why does town A fail even though it costs the least? Calculate town C's 5.0 bits by hand.

## Path 4: decomposition and the wider process

1. [Mapping](nodes/mapping.md) and [zigzagging](nodes/zigzagging.md), with [its drawing](nodes/fig-zigzag.md).
2. [The FR and DP hierarchy](nodes/fr-dp-hierarchy.md).
3. [Input constraints](nodes/input-constraint.md) and [system constraints](nodes/system-constraint.md).
4. [Equivalent and identical designs](nodes/equivalent-and-identical-designs.md).
5. [The V-model](nodes/v-model.md).
6. Process domain: [process design equation](nodes/process-design-equation.md) and [the concurrent engineering matrix](nodes/concurrent-engineering-matrix.md).

## Path 5: problem formulation, the paper's subject

1. [Problem formulation](nodes/problem-formulation.md).
2. Compare an [essential FR](nodes/essential-fr.md) with a [derived FR](nodes/derived-fr.md). See [the drawing](nodes/fig-essential-fr-emergence.md).
3. Checks: [non-substitutability](nodes/non-substitutability-test.md), [solution-neutral](nodes/solution-neutral.md), [acceptance](nodes/fr-acceptance.md), and [abstraction level](nodes/abstraction-level.md).
4. Worked cases: [flying object](nodes/ex-flying-object.md), [phone](nodes/ex-phone.md), [tank level](nodes/ex-tank-level.md), and [road vehicle](nodes/ex-road-vehicle.md).
5. Mistakes: [a solution inside an FR](nodes/how-in-what.md), [two FRs in one](nodes/compound-fr.md), [story restated](nodes/narrative-restatement.md), [FRs from user requirements](nodes/frs-from-user-requirements.md), and [early detail](nodes/premature-detail.md).
6. Consequences: [Theorem S3](nodes/theorem-s3.md), [ontological asymmetry](nodes/ontological-asymmetry.md), and [same essential FRs across designers](nodes/designer-invariance.md).
7. Theory behind formulation: [design knowledge](nodes/design-knowledge.md), [inference modes](nodes/inference-modes.md), and [limits of LLMs](nodes/llm-limits.md).

Why is "landing" not an essential FR of a flying object?

## Path 6: our reading for software

These notes apply the theory to software. They give this repository's interpretation, not the sources' account.

1. [The four domains in a software project](nodes/sw-domains.md).
2. [Constraints in a software project](nodes/sw-constraints.md).
3. [Reading a design matrix for software](nodes/sw-design-matrix.md).
4. [Signs of coupling in code](nodes/sw-coupling-signals.md).
5. [Information content for software choices](nodes/sw-information-content.md).
6. [How the lens works with the other review skills](nodes/sw-related-lenses.md).
7. [Person approval at the essential FRs](nodes/human-gate.md).

## Where the sources differ or stop

- The presentation calls the first domain the customer domain. The paper calls it the business domain.
- The presentation shows a decoupled matrix as lower triangular. The paper shows it as upper triangular. Both forms are triangular.
- The presentation asks for solution-neutral FRs everywhere. The paper argues that full neutrality holds only for essential FRs ([solution-neutral](nodes/solution-neutral.md)).
- The presentation asks about the beverage can, the knob on the shaft, and the mayor of Boston. It gives no answers, and the notes give none on its behalf.
- The paper cites earlier work for its claim about language models. It gives no new measurement.
- The presentation covers one introductory chapter. It names corollaries, most theorems, and complexity theory but gives little detail ([the deck as a source](nodes/suh-ch10.md)).
