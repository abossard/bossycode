# Map: reading paths through the graph

Start with [Axiomatic Design](nodes/axiomatic-design.md). Select a path below and read the notes in order.

## Start with the main idea

1. [Axiomatic Design](nodes/axiomatic-design.md): goal of the theory.
2. [Design](nodes/design.md): what and how.
3. [The four domains](nodes/four-domains.md), with [its drawing](nodes/fig-four-domains.md).
4. [Functional requirement](nodes/functional-requirement.md) and [design parameter](nodes/design-parameter.md).
5. [Keep needs independent](nodes/independence-axiom.md).
6. [The three forms of the matrix](nodes/fig-matrix-forms.md).
7. [Select what is most likely to work](nodes/information-axiom.md).
8. [Design range, system range, common range](nodes/fig-ranges.md).

## See what each part changes

1. [Design equation](nodes/design-equation.md) and [design matrix](nodes/design-matrix.md).
2. [Uncoupled](nodes/uncoupled-design.md), [decoupled](nodes/decoupled-design.md), and [coupled](nodes/coupled-design.md).
3. [DP sequence](nodes/dp-sequence.md): the order for a triangular matrix.
4. [Coupling shrinks the design range](nodes/coupling-shrinks-design-range.md), with [its drawing](nodes/fig-coupling-shrinks-range.md).
5. Counting: [Theorem 1](nodes/theorem-1-insufficient-dps.md), [redundant design](nodes/redundant-design.md), and [ideal design](nodes/ideal-design.md).
6. Worked cases: [refrigerator](nodes/ex-refrigerator.md), [tube bending](nodes/ex-tube-bending.md), and [electrical connector](nodes/ex-electrical-connector.md).
7. [The five common mistakes](nodes/common-mistakes.md).

Practice: [reorder the freezer matrix](nodes/ex-refrigerator.md).

## Compare the chance of success

1. [Design range](nodes/design-range.md), [system range](nodes/system-range.md), and [common range](nodes/common-range.md).
2. [Information content](nodes/information-content.md).
3. [Bias and variance](nodes/bias-and-variance.md) and [robust design](nodes/robust-design.md).
4. Worked cases: [buying a house](nodes/ex-buying-a-house.md) with [its drawing](nodes/fig-house-ranges.md), then [the van seat](nodes/ex-van-seat.md).

Why does town A fail even though it costs the least? Calculate town C's 5.0 bits by hand.

## Break a design into smaller parts

1. [Mapping](nodes/mapping.md) and [zigzagging](nodes/zigzagging.md), with [its drawing](nodes/fig-zigzag.md).
2. [The FR and DP hierarchy](nodes/fr-dp-hierarchy.md).
3. [Input constraints](nodes/input-constraint.md) and [system constraints](nodes/system-constraint.md).
4. [Equivalent and identical designs](nodes/equivalent-and-identical-designs.md).
5. [The V-model](nodes/v-model.md).
6. Process domain: [process design equation](nodes/process-design-equation.md) and [the concurrent engineering matrix](nodes/concurrent-engineering-matrix.md).

## State what you need before you design

1. [Problem formulation](nodes/problem-formulation.md).
2. Compare an [essential FR](nodes/essential-fr.md) with a [derived FR](nodes/derived-fr.md). Refer to [the drawing](nodes/fig-essential-fr-emergence.md).
3. Checks: [non-substitutability](nodes/non-substitutability-test.md), [solution-neutral](nodes/solution-neutral.md), [acceptance](nodes/fr-acceptance.md), and [abstraction level](nodes/abstraction-level.md).
4. Worked cases: [flying object](nodes/ex-flying-object.md), [phone](nodes/ex-phone.md), [tank level](nodes/ex-tank-level.md), and [road vehicle](nodes/ex-road-vehicle.md).
5. Mistakes: [a solution inside an FR](nodes/how-in-what.md), [two FRs in one](nodes/compound-fr.md), [story restated](nodes/narrative-restatement.md), [FRs from user requirements](nodes/frs-from-user-requirements.md), and [early detail](nodes/premature-detail.md).
6. Consequences: [Theorem S3](nodes/theorem-s3.md), [ontological asymmetry](nodes/ontological-asymmetry.md), and [same essential FRs across designers](nodes/designer-invariance.md).
7. Theory behind formulation: [design knowledge](nodes/design-knowledge.md), [inference modes](nodes/inference-modes.md), and [limits of LLMs](nodes/llm-limits.md).

Why is "landing" not an essential FR of a flying object?

## Apply the ideas to software

These notes apply the theory to software. They give this repository's interpretation, not the sources' account.

1. [The four domains in a software project](nodes/sw-domains.md).
2. [Constraints in a software project](nodes/sw-constraints.md).
3. [Reading a design matrix for software](nodes/sw-design-matrix.md).
4. [Signs of coupling in code](nodes/sw-coupling-signals.md).
5. [Information content for software choices](nodes/sw-information-content.md).
6. [How the lens works with the other review skills](nodes/sw-related-lenses.md).
7. [Person approval at the essential FRs](nodes/human-gate.md).

## Source references

- [Slide deck](nodes/suh-ch10.md)
- [Homay 2026](nodes/homay-2026.md)
- [Solution neutrality in the two sources](nodes/solution-neutral.md)
