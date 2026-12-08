# Map: reading paths through the graph

Use this map to study Axiomatic Design from the two sources.
Each path lists notes to read in order, and each note cites its slide or page.
Refer to [GLOSSARY.md](../GLOSSARY.md) for every permitted Axiomatic Design term, or open `explorer.html` in a browser.

## The principles in twelve sentences

1. Design is the interplay between what we want to get and how we get it ([design](nodes/design.md)).
2. The work moves across four domains: customer, functional, physical, and process. Each domain is the "how" for the one to its left ([four domains](nodes/four-domains.md)).
3. A functional requirement (FR) states what the design must do. One level holds a minimum independent set ([functional requirement](nodes/functional-requirement.md)).
4. A design parameter (DP) is the physical variable that meets one FR ([design parameter](nodes/design-parameter.md)).
5. Axiom 1 keeps the FRs independent of each other ([Independence Axiom](nodes/independence-axiom.md)).
6. The design matrix maps DPs to FRs. Diagonal is uncoupled, triangular is decoupled in one order, and all other shapes are coupled ([design matrix](nodes/design-matrix.md)).
7. Axiom 2 minimizes information content, which equals `log2(1 / P)` from the probability of success ([Information Axiom](nodes/information-axiom.md), [information content](nodes/information-content.md)).
8. Probability `P` is the share of the system range inside the design range ([common range](nodes/common-range.md)).
9. Designers write lower-level FRs only after selecting the parent DP, by zigzagging between domains ([zigzagging](nodes/zigzagging.md)).
10. Constraints limit permitted solutions and do not need to be independent ([constraint](nodes/constraint.md)).
11. Essential FRs come straight from customer needs before any solution. No lower decision can fix a bad first level ([essential FR](nodes/essential-fr.md), [Theorem S3](nodes/theorem-s3.md)).
12. Axioms check a design by deductive inference. Writing essential FRs uses induction and abduction, where language models struggle ([inference modes](nodes/inference-modes.md), [limits of LLMs](nodes/llm-limits.md)).

## Path 1: the idea in ten minutes

1. [Axiomatic Design](nodes/axiomatic-design.md): goal of the theory.
2. [Design](nodes/design.md): what and how.
3. [The four domains](nodes/four-domains.md), with [its drawing](nodes/fig-four-domains.md).
4. [Functional requirement](nodes/functional-requirement.md) and [design parameter](nodes/design-parameter.md).
5. [Independence Axiom](nodes/independence-axiom.md).
6. [The three forms of the matrix](nodes/fig-matrix-forms.md).
7. [Information Axiom](nodes/information-axiom.md).
8. [Design range, system range, common range](nodes/fig-ranges.md).

Check yourself: why does a triangular matrix pass Axiom 1 while a full matrix fails?

## Path 2: Axiom 1 in depth

1. [Design equation](nodes/design-equation.md) and [design matrix](nodes/design-matrix.md).
2. [Uncoupled](nodes/uncoupled-design.md), [decoupled](nodes/decoupled-design.md), and [coupled](nodes/coupled-design.md).
3. [DP sequence](nodes/dp-sequence.md): the order for a triangular matrix.
4. [Coupling shrinks the design range](nodes/coupling-shrinks-design-range.md), with [its drawing](nodes/fig-coupling-shrinks-range.md).
5. Counting: [Theorem 1](nodes/theorem-1-insufficient-dps.md), [redundant design](nodes/redundant-design.md), and [ideal design](nodes/ideal-design.md).
6. Worked cases: [refrigerator](nodes/ex-refrigerator.md), [tube bending](nodes/ex-tube-bending.md), and [electrical connector](nodes/ex-electrical-connector.md).
7. [The five common mistakes](nodes/common-mistakes.md).

Check yourself: reorder the refrigerator freezer matrix by hand, then compare with `python3 ../tools/adx.py matrix nodes/ex-refrigerator.md`.

## Path 3: Axiom 2 in depth

1. [Design range](nodes/design-range.md), [system range](nodes/system-range.md), and [common range](nodes/common-range.md).
2. [Information content](nodes/information-content.md).
3. [Bias and variance](nodes/bias-and-variance.md) and [robust design](nodes/robust-design.md).
4. Worked cases: [buying a house](nodes/ex-buying-a-house.md) with [its drawing](nodes/fig-house-ranges.md), then [the van seat](nodes/ex-van-seat.md).

Check yourself: why does town A fail even as the cheapest option? Calculate town C's 5.0 bits by hand.

## Path 4: decomposition and the wider process

1. [Mapping](nodes/mapping.md) and [zigzagging](nodes/zigzagging.md), with [its drawing](nodes/fig-zigzag.md).
2. [The FR and DP hierarchy](nodes/fr-dp-hierarchy.md).
3. [Input constraints](nodes/input-constraint.md) and [system constraints](nodes/system-constraint.md).
4. [Equivalent and identical designs](nodes/equivalent-and-identical-designs.md).
5. [The V-model](nodes/v-model.md).
6. Process domain: [process design equation](nodes/process-design-equation.md) and [the concurrent engineering matrix](nodes/concurrent-engineering-matrix.md).

## Path 5: problem formulation, the paper's subject

1. [Problem formulation](nodes/problem-formulation.md).
2. [Essential FR](nodes/essential-fr.md) against [derived FR](nodes/derived-fr.md), with [the drawing](nodes/fig-essential-fr-emergence.md).
3. Checks: [non-substitutability](nodes/non-substitutability-test.md), [solution-neutral](nodes/solution-neutral.md), [acceptance](nodes/fr-acceptance.md), and [abstraction level](nodes/abstraction-level.md).
4. Worked cases: [flying object](nodes/ex-flying-object.md), [phone](nodes/ex-phone.md), [tank level](nodes/ex-tank-level.md), and [road vehicle](nodes/ex-road-vehicle.md).
5. Mistakes: [a solution inside an FR](nodes/how-in-what.md), [two FRs in one](nodes/compound-fr.md), [story restated](nodes/narrative-restatement.md), [FRs from user requirements](nodes/frs-from-user-requirements.md), and [early detail](nodes/premature-detail.md).
6. Consequences: [Theorem S3](nodes/theorem-s3.md), [ontological asymmetry](nodes/ontological-asymmetry.md), and [same essential FRs across designers](nodes/designer-invariance.md).
7. Theory behind formulation: [design knowledge](nodes/design-knowledge.md), [inference modes](nodes/inference-modes.md), and [limits of LLMs](nodes/llm-limits.md).

Check yourself: why is "landing" not an essential FR of a flying object?

## Path 6: our reading for software

These notes hold this repository's reading for software, not the sources.

1. [The four domains in a software project](nodes/sw-domains.md).
2. [Constraints in a software project](nodes/sw-constraints.md).
3. [Reading a design matrix for software](nodes/sw-design-matrix.md).
4. [Signs of coupling in code](nodes/sw-coupling-signals.md).
5. [Information content for software choices](nodes/sw-information-content.md).
6. [How the lens works with the other review skills](nodes/sw-related-lenses.md).
7. [Person approval at the essential FRs](nodes/human-gate.md).

## Where the sources differ or stop

- The presentation calls the first domain the customer domain. The paper calls it the business domain.
- The presentation draws a decoupled matrix as a lower triangle, and the paper draws an upper triangle. The two forms are triangular.
- The presentation asks for solution-neutral FRs everywhere. The paper argues that full neutrality holds only for essential FRs ([solution-neutral](nodes/solution-neutral.md)).
- The presentation asks about the beverage can, the knob on the shaft, and the mayor of Boston with no answer. The notes record that silence and add no answer.
- The paper's claim about language models rests on citations, not a new measurement.
- The presentation is one introductory chapter. It names corollaries, most theorems, and complexity theory with little detail ([the deck as a source](nodes/suh-ch10.md)).
