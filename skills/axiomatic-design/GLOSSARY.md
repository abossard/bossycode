# Axiomatic Design Glossary

This file lists the permitted [Axiomatic Design](#axiomatic-design) terms for text that obeys ASD-STE100.
Each term is in the MIT OpenCourseWare presentation (`suh-ch10`, slides 1 to 81) or in Homay 2026 (`homay-2026`, pages 1 to 14).
Each explanation uses only ASD-STE100 words and links to other terms in this file.

## Abduction

Sources: `homay-2026 p5 p6 p10 p12`

A method of logic that starts from partial facts and selects the best possible cause.
Designers use abduction during [problem formulation](#problem-formulation) to recommend [essential FRs](#essential-fr) from [customer needs](#customer-need).

## Abstract thinking

Sources: `homay-2026 p1 p3 p10 p11 p12 p13`

Mental work that looks at the general properties of a problem and keeps details out until later.
Designers use abstract thinking to find [essential FRs](#essential-fr) before they select a [design parameter](#design-parameter).

## Algorithmic approach

Sources: `suh-ch10 s33`

A step-by-step method that builds a [design](#design) from fixed rules instead of [axioms](#axiom).
The presentation compares this method with the [axiomatic approach](#axiomatic-approach).

## Analysis

Sources: `suh-ch10 s41 s55 s69; homay-2026 p5`

An examination of a [design](#design) or problem to find its properties and check its results.
In a [bidirectional design process](#bidirectional-design-process), designers do analysis together with [synthesis](#synthesis).

## Axiom

Sources: `suh-ch10 s5 s8 s37 s47; homay-2026 p3 p4 p5`

A basic truth with no counterexample and no exception.
You cannot get an axiom from other laws of nature.
[Axiomatic Design](#axiomatic-design) uses two axioms: the [Independence Axiom](#independence-axiom) and the [Information Axiom](#information-axiom).

## Axiomatic approach

Sources: `suh-ch10 s33`

A method that builds a science base for [design](#design) from basic [axioms](#axiom), [corollaries](#corollary), and [theorems](#theorem).
The presentation compares this method with the [algorithmic approach](#algorithmic-approach).

## Axiomatic Design

Symbol: `AD`
Sources: `suh-ch10 s1 s3 s14 s34 s35 s36 s37 s45 s46; homay-2026 p1 p3 p4`

A design theory by Nam P. Suh that checks every [design](#design) decision against two [axioms](#axiom).
The theory uses [four domains](#four-domains), the [Independence Axiom](#independence-axiom), and the [Information Axiom](#information-axiom).

## Bias

Sources: `suh-ch10 s19 s74 s81`

The distance between the target value of a [design range](#design-range) and the peak value of a [system range](#system-range).
To make a [robust design](#robust-design), remove bias and decrease [variance](#variance).

## Bidirectional design process

Sources: `homay-2026 p5`

A [design process](#design-process) where designers do [analysis](#analysis) of the "what" and [synthesis](#synthesis) of the "how" at the same time.
Designers build [design knowledge](#design-knowledge) step by step when the link from "what" to "how" is not direct.

## Bit

Sources: `suh-ch10 s80`

The unit for [information content](#information-content).
One bit is equal to `log2(2)`, which matches a [probability of success](#probability-of-success) of 0.5.

## Business domain

Sources: `homay-2026 p2 p3 p4 p5 p6 p7 p11`

The paper's name for the [customer domain](#customer-domain), which holds [customer needs](#customer-need) and [customer attributes](#customer-attribute).
Designers change needs from this [domain](#domain) into [essential FRs](#essential-fr) in the [functional domain](#functional-domain).

## Causal directionality

Sources: `homay-2026 p8`

The one-way direction of change from [essential FRs](#essential-fr) to lower levels of a [design](#design).
A change to an [essential FR](#essential-fr) changes the [design parameters](#design-parameter) and [derived FRs](#derived-fr), but a change below cannot change an [essential FR](#essential-fr).

## Characteristic vector

Sources: `suh-ch10 s3 s4`

The [vector](#vector) of items that shows one of the [four domains](#four-domains).
The four vectors are `{CA}`, `{FR}`, `{DP}`, and `{PV}`.

## Common range

Symbol: `Acr`
Sources: `suh-ch10 s15 s19 s74 s75`

The part of the [system range](#system-range) that stays inside the [design range](#design-range).
Divide the area of the common range by the area of the [system range](#system-range) to calculate the [probability of success](#probability-of-success).

## Complexity

Sources: `suh-ch10 s20 s37; homay-2026 p8 p11 p13`

A measure of how hard it is to meet all [functional requirements](#functional-requirement) with the necessary certainty.
[Coupling](#coupling) between [functional requirements](#functional-requirement) increases complexity across the [design](#design).

## Concurrent engineering matrix

Symbol: `[C]`
Sources: `suh-ch10 s70`

The [matrix](#matrix) product `[C] = [A][B]` that links [functional requirements](#functional-requirement) directly to [process variables](#process-variable).
In this product, `[A]` is the product [design matrix](#design-matrix) and `[B]` is the [process design](#process-design) [matrix](#matrix).

## Constraint

Symbol: `C`
Sources: `suh-ch10 s6 s48; homay-2026 p1 p2 p4 p9`

A limit or condition on permitted [design](#design) solutions.
Unlike [functional requirements](#functional-requirement), constraints do not need to be independent of each other.
There are two types: [input constraint](#input-constraint) and [system constraint](#system-constraint).

## Corollary

Sources: `suh-ch10 s5 s37; homay-2026 p4`

A rule or result that comes directly from one or more [axioms](#axiom) or true rules.
Designers use corollaries together with [theorems](#theorem) during the [design process](#design-process).

## Coupled design

Sources: `suh-ch10 s12 s15 s23 s71; homay-2026 p5`

A [design](#design) whose [design matrix](#design-matrix) is neither [diagonal](#diagonal) nor [triangular](#triangular).
When you adjust one [design parameter](#design-parameter) to meet one [functional requirement](#functional-requirement), you change another [functional requirement](#functional-requirement).
A coupled design breaks the [Independence Axiom](#independence-axiom).

## Coupling

Sources: `suh-ch10 s22 s81; homay-2026 p8 p13`

The unwanted link where one [design parameter](#design-parameter) changes two or more [functional requirements](#functional-requirement) with no independent order.
Coupling decreases the permitted [design range](#design-range) and makes a [design](#design) less stable.

## Customer attribute

Symbol: `CA`
Sources: `suh-ch10 s3 s4; homay-2026 p3 p6 p7 p10 p11`

A property or result that the customer wants from a product or system.
Customer attributes sit in the [customer domain](#customer-domain) and map to [functional requirements](#functional-requirement).

## Customer domain

Sources: `suh-ch10 s3 s4; homay-2026 p3 p9`

The first of the [four domains](#four-domains), which holds [customer needs](#customer-need) and [customer attributes](#customer-attribute).
The paper also calls this [domain](#domain) the [business domain](#business-domain).

## Customer need

Sources: `suh-ch10 s16 s41; homay-2026 p1 p2 p3 p4 p5 p6 p8 p9`

What the customer wants to get from the system, in the customer's words.
Designers change customer needs and [input constraints](#input-constraint) into [essential FRs](#essential-fr) during [problem formulation](#problem-formulation).

## Decomposition

Sources: `suh-ch10 s14 s57 s61 s63; homay-2026 p1 p3 p4 p6 p7 p8 p11`

The step-by-step split of high-level [functional requirements](#functional-requirement) and [design parameters](#design-parameter) into lower levels.
Designers do decomposition by [zigzagging](#zigzagging) between the [functional domain](#functional-domain) and the [physical domain](#physical-domain).

## Decoupled design

Sources: `suh-ch10 s12 s15 s22 s66 s81; homay-2026 p3 p5`

A [design](#design) whose [design matrix](#design-matrix) is [triangular](#triangular) after you put its rows and columns in order.
A decoupled design obeys the [Independence Axiom](#independence-axiom) only when you set the [design parameters](#design-parameter) in that fixed sequence.

## Deductive inference

Sources: `homay-2026 p5 p12`

A method of logic where true starting facts make the result necessarily true.
Designers use deductive inference when they check a [design matrix](#design-matrix) with the [Independence Axiom](#independence-axiom) or the [Information Axiom](#information-axiom).

## Derived FR

Sources: `homay-2026 p3 p6 p7 p8 p9 p10 p12`

A [functional requirement](#functional-requirement) below the first level of the [FR-DP hierarchy](#fr-dp-hierarchy).
A derived FR comes from a [design parameter](#design-parameter) that you selected above it.
A derived FR is [solution-contingent](#solution-contingent) and absorbs [system constraints](#system-constraint).

## Design

Sources: `suh-ch10 s42; homay-2026 p1`

The back-and-forth work between what we want to get and how we get it.
In [Axiomatic Design](#axiomatic-design), this work moves across the [four domains](#four-domains).

## Design equation

Sources: `suh-ch10 s10 s13 s66; homay-2026 p4`

An equation that links two adjacent [domains](#domain) with a [design matrix](#design-matrix).
The [product design equation](#product-design-equation) is `{FR} = [A]{DP}`, and the [process design](#process-design) equation is `{DP} = [B]{PV}`.

## Design knowledge

Symbol: `KD`
Sources: `homay-2026 p5 p6 p7`

The joined knowledge of what the system must do (`KW`) and how the system does it (`KH`).
Each selected [design parameter](#design-parameter) adds [system constraints](#system-constraint) (`Csys`) that limit `KW` at the next level.

## Design matrix

Symbol: `[A]`
Sources: `suh-ch10 s10 s12 s13; homay-2026 p5`

The [matrix](#matrix) in a [design equation](#design-equation) that shows which [design parameter](#design-parameter) changes which [functional requirement](#functional-requirement).
Each cell has an `X` when a change to that column changes that row, or a `0` when it does not.
Its shape sorts a [design](#design) into an [uncoupled design](#uncoupled-design), a [decoupled design](#decoupled-design), or a [coupled design](#coupled-design).

## Design parameter

Symbol: `DP`
Sources: `suh-ch10 s3 s4 s7 s14 s71; homay-2026 p2 p3 p4 p6 p10 p12`

A primary physical variable in the [physical domain](#physical-domain) that meets one [functional requirement](#functional-requirement).
It is the "how" that answers the "what" of the [functional domain](#functional-domain).

## Design process

Sources: `suh-ch10 s41 s69; homay-2026 p1 p3 p4 p5 p6 p8 p12`

The sequence of steps from [customer needs](#customer-need) to problem setup, solution build, [analysis](#analysis), and final check against needs.
In [Axiomatic Design](#axiomatic-design), this process uses [mapping](#mapping), [zigzagging](#zigzagging), and the two [axioms](#axiom).

## Design range

Symbol: `dr`
Sources: `suh-ch10 s15 s17 s19 s22 s74 s75 s80; homay-2026 p4 p9 p10`

The permitted band of values for a [functional requirement](#functional-requirement).
A [design](#design) meets the [functional requirement](#functional-requirement) when its output stays inside the design range.

## Diagonal

Sources: `suh-ch10 s70; homay-2026 p5`

A square [matrix](#matrix) shape where non-zero marks sit only on the line from top-left to bottom-right.
A diagonal [design matrix](#design-matrix) shows an [uncoupled design](#uncoupled-design).

## Domain

Sources: `suh-ch10 s3 s4 s6 s7 s14; homay-2026 p2 p3 p4 p5 p6 p7 p8 p9`

One of the separate areas of the design world in [Axiomatic Design](#axiomatic-design).
Each domain holds one [characteristic vector](#characteristic-vector), and [mapping](#mapping) connects adjacent domains.

## Epistemological

Sources: `homay-2026 p7 p12`

Related to what a designer knows at a given stage of [decomposition](#decomposition).
The paper calls [derived FRs](#derived-fr) epistemological because they come from [design knowledge](#design-knowledge) and earlier [design parameter](#design-parameter) selections.

## Equivalent design

Sources: `suh-ch10 s58`

Two different [designs](#design) that meet the same top-level [functional requirements](#functional-requirement) with different [hierarchies](#hierarchy).
Contrast this term with [identical design](#identical-design).

## Essential FR

Sources: `homay-2026 p3 p4 p5 p6 p7 p8 p9 p10 p11 p12 p13`

A first-level [functional requirement](#functional-requirement) that comes directly from [customer needs](#customer-need) and [input constraints](#input-constraint).
An essential FR is [solution-neutral](#solution-neutral), [non-substitutable](#non-substitutable), and part of a minimum independent set.
It has [ontological priority](#ontological-priority) over every [derived FR](#derived-fr) and [design parameter](#design-parameter).

## Four domains

Sources: `suh-ch10 s3 s4`

The four areas of the design world: [customer domain](#customer-domain), [functional domain](#functional-domain), [physical domain](#physical-domain), and [process domain](#process-domain).
Each area to the right gives the "how" for the "what" in the area to its left.

## FR-DP hierarchy

Sources: `suh-ch10 s14 s16 s20 s57; homay-2026 p4 p7`

The paired top-down [hierarchy](#hierarchy) of [functional requirements](#functional-requirement) and [design parameters](#design-parameter) that [zigzagging](#zigzagging) builds.
[Essential FRs](#essential-fr) sit at the top, and [derived FRs](#derived-fr) sit below them.

## Functional domain

Sources: `suh-ch10 s3 s4 s6 s14 s57; homay-2026 p3 p4 p5 p7 p8 p11 p12`

The second of the [four domains](#four-domains), which holds the [functional requirements](#functional-requirement).
It states what the [design](#design) must do.

## Functional requirement

Symbol: `FR`
Sources: `suh-ch10 s3 s4 s6 s8 s14; homay-2026 p1 p3 p7 p11 p12`

One item in the minimum set of independent requirements that completely states what the [design](#design) must do.
Each functional requirement sits in the [functional domain](#functional-domain) and has a [design range](#design-range).

## Hierarchy

Sources: `suh-ch10 s14 s16 s20 s57; homay-2026 p4 p7`

A tree of levels from the top general layer down to detailed parts.
In [Axiomatic Design](#axiomatic-design), [decomposition](#decomposition) builds the [FR-DP hierarchy](#fr-dp-hierarchy).

## House of Quality

Sources: `homay-2026 p9`

A table method that Suh names as a possible aid for [problem formulation](#problem-formulation) when you improve an existing [design](#design).

## Ideal design

Sources: `suh-ch10 s71 s72`

A [design](#design) where the count of [design parameters](#design-parameter) is equal to the count of [functional requirements](#functional-requirement) and the [Independence Axiom](#independence-axiom) holds.
Refer to [Theorem 4](#theorem-4).

## Identical design

Sources: `suh-ch10 s58`

Two [designs](#design) that meet the same [functional requirements](#functional-requirement) and have the same [hierarchy](#hierarchy) structure.
Contrast this term with [equivalent design](#equivalent-design).

## Imaginary complexity

Sources: `homay-2026 p11`

Apparent uncertainty that is not real uncertainty, but comes from the designer's lack of knowledge of the [design](#design).
Adding too much detail too early during [problem formulation](#problem-formulation) can cause imaginary complexity.

## Independence Axiom

Symbol: `Axiom 1`
Sources: `suh-ch10 s8 s14 s15 s23 s72; homay-2026 p3 p4 p7`

The first [axiom](#axiom) of [Axiomatic Design](#axiomatic-design): keep the [functional requirements](#functional-requirement) independent of each other.
An [uncoupled design](#uncoupled-design) and a [decoupled design](#decoupled-design) obey this axiom, and a [coupled design](#coupled-design) breaks it.

## Induction

Sources: `homay-2026 p5 p6 p12`

A method of logic that draws a general rule from past cases or counts in a full set of facts.
The paper states that [problem formulation](#problem-formulation) uses induction and [abduction](#abduction) instead of [deductive inference](#deductive-inference).

## Information Axiom

Symbol: `Axiom 2`
Sources: `suh-ch10 s8 s14 s15 s73; homay-2026 p3 p4`

The second [axiom](#axiom) of [Axiomatic Design](#axiomatic-design): minimize the [information content](#information-content) of the [design](#design).
Among designs that obey the [Independence Axiom](#independence-axiom), the best design has the smallest [information content](#information-content) and the highest [probability of success](#probability-of-success).

## Information content

Symbol: `I`
Sources: `suh-ch10 s8 s14 s15 s73 s75 s80 s81; homay-2026 p8 p13`

A number in [bits](#bit) equal to `I = log2(1 / P)`, where `P` is the [probability of success](#probability-of-success) for one [functional requirement](#functional-requirement).
For an [uncoupled design](#uncoupled-design), add the values of `I` for all [functional requirements](#functional-requirement) to get the total.
When `P` is zero, `I` is infinite and the [design](#design) cannot work.

## Input constraint

Sources: `suh-ch10 s6 s48; homay-2026 p2 p3 p4 p6 p8 p9 p10 p12`

A [constraint](#constraint) that comes with the starting specifications of the task.
Every recommended [design](#design) must obey every input constraint.
During [problem formulation](#problem-formulation), [essential FRs](#essential-fr) absorb input constraints.

## Mapping

Sources: `suh-ch10 s3 s14 s16; homay-2026 p3 p5 p6`

The move from one [domain](#domain) to the next [domain](#domain) to its right.
For each "what" on the left, the designer selects a "how" on the right.

## Matrix

Sources: `suh-ch10 s10 s11 s12 s13 s70; homay-2026 p5`

A rectangular table of rows and columns that holds numbers or marks.
In [Axiomatic Design](#axiomatic-design), a matrix shows a [design matrix](#design-matrix) or a [concurrent engineering matrix](#concurrent-engineering-matrix).

## Non-substitutable

Sources: `homay-2026 p8 p12`

A property of an [essential FR](#essential-fr) where you cannot remove or replace that function without making the system a different type of system.
For example, a road vehicle stops being a road vehicle if you remove "stop" or "turn".

## Ontological asymmetry

Sources: `homay-2026 p7 p12`

The unequal relation between [essential FRs](#essential-fr) and first-level [design parameters](#design-parameter).
A change to an [essential FR](#essential-fr) changes the [design parameters](#design-parameter) and every lower level.
A change to a [design parameter](#design-parameter) cannot change an [essential FR](#essential-fr).

## Ontological priority

Sources: `homay-2026 p8 p12`

The top rank of [essential FRs](#essential-fr) in a [design](#design), where they set the permitted solution space before you select any [design parameter](#design-parameter).
This priority causes [causal directionality](#causal-directionality) and [ontological asymmetry](#ontological-asymmetry).

## Physical domain

Sources: `suh-ch10 s3 s4 s7 s14 s18 s57; homay-2026 p3 p4 p5 p6 p7 p9`

The third of the [four domains](#four-domains), which holds the [design parameters](#design-parameter).
It states how the [design](#design) meets the [functional requirements](#functional-requirement).

## Probability

Symbol: `P`
Sources: `suh-ch10 s15 s19 s73 s74 s75; homay-2026 p3`

A number from 0 to 1 that measures how likely an event is to occur.
In [Axiomatic Design](#axiomatic-design), `P` is the [probability of success](#probability-of-success) for a [functional requirement](#functional-requirement).

## Probability density function

Symbol: `p.d.f.`
Sources: `suh-ch10 s15 s19 s74`

A curve that shows how likely each value of a [functional requirement](#functional-requirement) is for a given [design](#design).
The curve sets the [system range](#system-range), and the area under the curve inside the [design range](#design-range) is the [common range](#common-range).

## Probability of success

Symbol: `P`
Sources: `suh-ch10 s75; homay-2026 p3`

The [probability](#probability) that a [design](#design) meets a [functional requirement](#functional-requirement) inside its [design range](#design-range).
Divide the area of the [common range](#common-range) by the area of the [system range](#system-range) to calculate it.

## Problem formulation

Sources: `homay-2026 p1 p2 p3 p4 p5 p6 p7 p8 p9 p10 p11 p12`

The first step of [Axiomatic Design](#axiomatic-design), which changes [customer needs](#customer-need) and [input constraints](#input-constraint) into a minimum set of independent [essential FRs](#essential-fr).
Problem formulation is complete when each [essential FR](#essential-fr) has its [design range](#design-range) and [input constraints](#input-constraint).

## Process design

Sources: `suh-ch10 s13; homay-2026 p4`

The [mapping](#mapping) from [design parameters](#design-parameter) in the [physical domain](#physical-domain) to [process variables](#process-variable) in the [process domain](#process-domain).
Its [design equation](#design-equation) is `{DP} = [B]{PV}`, where `[B]` is the process [design matrix](#design-matrix).

## Process domain

Sources: `suh-ch10 s3 s4 s7; homay-2026 p3`

The fourth of the [four domains](#four-domains), which holds the [process variables](#process-variable).
It states how you build or make the [design parameters](#design-parameter).

## Process variable

Symbol: `PV`
Sources: `suh-ch10 s3 s4 s7 s13; homay-2026 p3`

A primary variable in the [process domain](#process-domain) that makes or controls one or more [design parameters](#design-parameter).
Process variables sit in the `{PV}` [characteristic vector](#characteristic-vector).

## Product design equation

Sources: `homay-2026 p4`

The [design equation](#design-equation) `{FR} = [A]{DP}` that links the [functional domain](#functional-domain) to the [physical domain](#physical-domain).
In this equation, `[A]` is the [design matrix](#design-matrix).

## Redundant design

Sources: `suh-ch10 s71 s72`

A [design](#design) that has more [design parameters](#design-parameter) than [functional requirements](#functional-requirement).
A redundant design can obey or break the [Independence Axiom](#independence-axiom).
Refer to [Theorem 3](#theorem-3).

## Robust design

Sources: `suh-ch10 s22 s56 s81`

A [design](#design) whose [functional requirements](#functional-requirement) stay inside their [design ranges](#design-range) even when its [design parameters](#design-parameter) change.
You get a robust design when you minimize [information content](#information-content) by removing [bias](#bias) and decreasing [variance](#variance).

## Solution-contingent

Sources: `homay-2026 p7 p8 p12`

A property of a [derived FR](#derived-fr) whose content comes from an earlier [design parameter](#design-parameter) selection and its [system constraints](#system-constraint).
Contrast this term with [solution-neutral](#solution-neutral).

## Solution-neutral

Sources: `suh-ch10 s28; homay-2026 p1 p3 p7 p8 p9 p12`

A way to write a [functional requirement](#functional-requirement) so that it states what the system must do without naming a solution or [design parameter](#design-parameter).
The paper argues that full solution-neutral wording is possible only for [essential FRs](#essential-fr).

## Synthesis

Sources: `suh-ch10 s41; homay-2026 p5`

The step where a designer makes or joins parts to build a candidate solution.
In a [bidirectional design process](#bidirectional-design-process), designers do synthesis together with [analysis](#analysis).

## System constraint

Symbol: `Csys`
Sources: `suh-ch10 s6 s48; homay-2026 p4 p6 p9 p10`

A [constraint](#constraint) that comes from the operating environment or from a [design parameter](#design-parameter) that you selected at a higher level.
System constraints limit the [derived FRs](#derived-fr) at lower levels of [decomposition](#decomposition).

## System range

Symbol: `sr`
Sources: `suh-ch10 s15 s18 s19 s74 s75 s80`

The range of values that a given [design](#design) actually gives for a [functional requirement](#functional-requirement).
A [probability density function](#probability-density-function) shows the system range, and its overlap with the [design range](#design-range) is the [common range](#common-range).

## Theorem

Sources: `suh-ch10 s37 s71 s72 s81; homay-2026 p4 p9`

A rule that comes by logic from the [axioms](#axiom) of [Axiomatic Design](#axiomatic-design).
The sources list [Theorem 1](#theorem-1), [Theorem 3](#theorem-3), [Theorem 4](#theorem-4), and [Theorem S3](#theorem-s3).

## Theorem 1

Sources: `suh-ch10 s71 s81`

A [theorem](#theorem) that tells us that a [design](#design) with fewer [design parameters](#design-parameter) than [functional requirements](#functional-requirement) is always a [coupled design](#coupled-design).

## Theorem 3

Sources: `suh-ch10 s72`

A [theorem](#theorem) that slide 72 gives for a [redundant design](#redundant-design), where the count of [design parameters](#design-parameter) is more than the count of [functional requirements](#functional-requirement).

## Theorem 4

Sources: `suh-ch10 s72`

A [theorem](#theorem) that slide 72 gives for an [ideal design](#ideal-design).
In an [ideal design](#ideal-design), the count of [design parameters](#design-parameter) is equal to the count of [functional requirements](#functional-requirement), and the [Independence Axiom](#independence-axiom) holds.

## Theorem S3

Sources: `homay-2026 p9`

A [theorem](#theorem) that tells us that no lower-level [design](#design) decision can repair an incorrect first-level [functional requirement](#functional-requirement).

## Triangular

Sources: `suh-ch10 s70; homay-2026 p5`

A square [matrix](#matrix) shape where all non-zero marks sit on the [diagonal](#diagonal) and on only one side of it.
A triangular [design matrix](#design-matrix) shows a [decoupled design](#decoupled-design).

## Uncoupled design

Sources: `suh-ch10 s12 s15 s22 s67 s73; homay-2026 p3 p5 p9`

A [design](#design) whose [design matrix](#design-matrix) is [diagonal](#diagonal).
Each [design parameter](#design-parameter) changes only its own [functional requirement](#functional-requirement), so you can set the [design parameters](#design-parameter) in any order.
An uncoupled design obeys the [Independence Axiom](#independence-axiom).

## V-model

Sources: `suh-ch10 s16`

A V-shaped diagram of system [design](#design) and build work.
The left arm builds the [FR-DP hierarchy](#fr-dp-hierarchy) top-down from [customer needs](#customer-need), the bottom sets modules, and the right arm puts physical parts together bottom-up.

## Variance

Sources: `suh-ch10 s74 s81`

A measure of how wide a [system range](#system-range) spreads around its mean value.
To make a [robust design](#robust-design), remove [bias](#bias) and decrease variance.

## Vector

Sources: `suh-ch10 s3 s4`

An ordered list of items that you write inside braces, for example `{FR}` or `{DP}`.
Each of the [four domains](#four-domains) has one [characteristic vector](#characteristic-vector).

## Zigzagging

Sources: `suh-ch10 s14 s57; homay-2026 p3 p4 p6 p7 p8 p9 p12`

The back-and-forth [decomposition](#decomposition) between the [functional domain](#functional-domain) and the [physical domain](#physical-domain).
You select a [design parameter](#design-parameter) for a [functional requirement](#functional-requirement), then go back to the [functional domain](#functional-domain) to write its [derived FRs](#derived-fr).
