# Axiomatic Design Glossary

Use these [Axiomatic Design](#axiomatic-design) terms in ASD-STE100 text.
Each term is in the MIT OpenCourseWare presentation (`suh-ch10`, slides 1 to 81) or in Homay 2026 (`homay-2026`, pages 1 to 14).
Each definition uses only ASD-STE100 words and links to related terms.

## Abduction

Sources: `homay-2026 p5 p6 p10 p12`

A way to select the most likely cause from incomplete facts.
During [problem formulation](#problem-formulation), designers use abduction to recommend [essential FRs](#essential-fr) based on [customer needs](#customer-need).

## Abstract thinking

Sources: `homay-2026 p1 p3 p10 p11 p12 p13`

Thinking about the general properties of a problem and leaving the details until later.
Designers use abstract thinking to find [essential FRs](#essential-fr) before they select a [design parameter](#design-parameter).

## Algorithmic approach

Sources: `suh-ch10 s33`

A step-by-step method that builds a [design](#design) from fixed rules instead of [axioms](#axiom).
The presentation compares this method with the [axiomatic approach](#axiomatic-approach).

## Analysis

Sources: `suh-ch10 s41 s55 s69; homay-2026 p5`

An examination of a [design](#design) or problem to find its properties and check its results.
In a [bidirectional design process](#bidirectional-design-process), designers use analysis and [synthesis](#synthesis) at the same time.

## Axiom

Sources: `suh-ch10 s5 s8 s37 s47; homay-2026 p3 p4 p5`

A basic truth with no counterexample and no exception.
You cannot derive an axiom from other laws of nature.
[Axiomatic Design](#axiomatic-design) uses two axioms: the [Independence Axiom](#independence-axiom) and the [Information Axiom](#information-axiom).

## Axiomatic approach

Sources: `suh-ch10 s33`

A method that gives [design](#design) a scientific basis in [axioms](#axiom), [corollaries](#corollary), and [theorems](#theorem).
The presentation compares this method with the [algorithmic approach](#algorithmic-approach).

## Axiomatic Design

Symbol: `AD`
Sources: `suh-ch10 s1 s3 s14 s34 s35 s36 s37 s45 s46; homay-2026 p1 p3 p4`

Nam P. Suh's theory for checking each [design](#design) decision against two [axioms](#axiom).
It uses [four domains](#four-domains), the [Independence Axiom](#independence-axiom), and the [Information Axiom](#information-axiom).

## Bias

Sources: `suh-ch10 s19 s74 s81`

The distance between the target value of a [design range](#design-range) and the peak value of a [system range](#system-range).
For a [robust design](#robust-design), remove bias and reduce [variance](#variance).

## Bidirectional design process

Sources: `homay-2026 p5`

A [design process](#design-process) in which designers use [analysis](#analysis) for the "what" and [synthesis](#synthesis) for the "how" at the same time.
If there is no direct link from "what" to "how", designers build [design knowledge](#design-knowledge) step by step.

## Bit

Sources: `suh-ch10 s80`

The unit for [information content](#information-content).
One bit equals `log2(2)`, which corresponds to a [probability of success](#probability-of-success) of 0.5.

## Business domain

Sources: `homay-2026 p2 p3 p4 p5 p6 p7 p11`

The paper's name for the [customer domain](#customer-domain), which contains [customer needs](#customer-need) and [customer attributes](#customer-attribute).
Designers use needs from this [domain](#domain) to write [essential FRs](#essential-fr) in the [functional domain](#functional-domain).

## Causal directionality

Sources: `homay-2026 p8`

Change goes one way, from [essential FRs](#essential-fr) to lower levels of a [design](#design).
A change to an [essential FR](#essential-fr) changes the [design parameters](#design-parameter) and [derived FRs](#derived-fr). A change at a lower level cannot change an [essential FR](#essential-fr).

## Characteristic vector

Sources: `suh-ch10 s3 s4`

The [vector](#vector) that lists the items in one of the [four domains](#four-domains).
The four vectors are `{CA}`, `{FR}`, `{DP}`, and `{PV}`.

## Common range

Symbol: `Acr`
Sources: `suh-ch10 s15 s19 s74 s75`

The part of the [system range](#system-range) within the [design range](#design-range).
Divide the area of the common range by the area of the [system range](#system-range) to calculate the [probability of success](#probability-of-success).

## Complexity

Sources: `suh-ch10 s20 s37; homay-2026 p8 p11 p13`

A measure of how hard it is to meet all [functional requirements](#functional-requirement) with the necessary certainty.
[Coupling](#coupling) between [functional requirements](#functional-requirement) increases complexity across the [design](#design).

## Concurrent engineering matrix

Symbol: `[C]`
Sources: `suh-ch10 s70`

The [matrix](#matrix) product `[C] = [A][B]` that links [functional requirements](#functional-requirement) directly to [process variables](#process-variable).
Here, `[A]` is the product [design matrix](#design-matrix) and `[B]` is the [process design](#process-design) [matrix](#matrix).

## Constraint

Symbol: `C`
Sources: `suh-ch10 s6 s48; homay-2026 p1 p2 p4 p9`

A limit or condition that a [design](#design) must obey.
Unlike [functional requirements](#functional-requirement), constraints do not need to be independent of each other.
There are two types: [input constraint](#input-constraint) and [system constraint](#system-constraint).

## Corollary

Sources: `suh-ch10 s5 s37; homay-2026 p4`

A rule or result that follows directly from one or more [axioms](#axiom) or true rules.
Designers use corollaries and [theorems](#theorem) in the [design process](#design-process).

## Coupled design

Sources: `suh-ch10 s12 s15 s23 s71; homay-2026 p5`

A [design](#design) whose [design matrix](#design-matrix) is neither [diagonal](#diagonal) nor [triangular](#triangular).
If you adjust one [design parameter](#design-parameter) to meet one [functional requirement](#functional-requirement), you change another [functional requirement](#functional-requirement).
A coupled design breaks the [Independence Axiom](#independence-axiom).

## Coupling

Sources: `suh-ch10 s22 s81; homay-2026 p8 p13`

An unwanted link in which one [design parameter](#design-parameter) changes two or more [functional requirements](#functional-requirement). No order of adjustment keeps the requirements independent.
Coupling reduces the [design range](#design-range) and makes a [design](#design) less stable.

## Customer attribute

Symbol: `CA`
Sources: `suh-ch10 s3 s4; homay-2026 p3 p6 p7 p10 p11`

A property or result that the customer wants from a product or system.
Designers map customer attributes from the [customer domain](#customer-domain) to [functional requirements](#functional-requirement).

## Customer domain

Sources: `suh-ch10 s3 s4; homay-2026 p3 p9`

The first of the [four domains](#four-domains). It contains [customer needs](#customer-need) and [customer attributes](#customer-attribute).
The paper also calls this [domain](#domain) the [business domain](#business-domain).

## Customer need

Sources: `suh-ch10 s16 s41; homay-2026 p1 p2 p3 p4 p5 p6 p8 p9`

What the customer wants from the system, in the customer's own words.
Designers use customer needs and [input constraints](#input-constraint) to write [essential FRs](#essential-fr) during [problem formulation](#problem-formulation).

## Decomposition

Sources: `suh-ch10 s14 s57 s61 s63; homay-2026 p1 p3 p4 p6 p7 p8 p11`

Splitting high-level [functional requirements](#functional-requirement) and [design parameters](#design-parameter) into lower levels, one level at a time.
Designers do this by [zigzagging](#zigzagging) between the [functional domain](#functional-domain) and the [physical domain](#physical-domain).

## Decoupled design

Sources: `suh-ch10 s12 s15 s22 s66 s81; homay-2026 p3 p5`

A [design](#design) with a [design matrix](#design-matrix) that is [triangular](#triangular) when you put its rows and columns in order.
Set the [design parameters](#design-parameter) in that fixed order to obey the [Independence Axiom](#independence-axiom).

## Deductive inference

Sources: `homay-2026 p5 p12`

A way to reach a conclusion that must be true if the starting facts are true.
Designers use deductive inference when they check a [design matrix](#design-matrix) with the [Independence Axiom](#independence-axiom) or the [Information Axiom](#information-axiom).

## Derived FR

Sources: `homay-2026 p3 p6 p7 p8 p9 p10 p12`

A [functional requirement](#functional-requirement) below the first level of the [FR-DP hierarchy](#fr-dp-hierarchy).
A derived FR comes from a [design parameter](#design-parameter) that you select at a higher level.
A derived FR is [solution-contingent](#solution-contingent) and absorbs [system constraints](#system-constraint).

## Design

Sources: `suh-ch10 s42; homay-2026 p1`

The work of going back and forth between what you need and how you get it.
In [Axiomatic Design](#axiomatic-design), you do this work across the [four domains](#four-domains).

## Design equation

Sources: `suh-ch10 s10 s13 s66; homay-2026 p4`

An equation that links two adjacent [domains](#domain) with a [design matrix](#design-matrix).
The [product design equation](#product-design-equation) is `{FR} = [A]{DP}`, and the [process design](#process-design) equation is `{DP} = [B]{PV}`.

## Design knowledge

Symbol: `KD`
Sources: `homay-2026 p5 p6 p7`

Knowledge of what the system must do (`KW`) and how it does it (`KH`).
Each [design parameter](#design-parameter) that you select adds [system constraints](#system-constraint) (`Csys`) that limit `KW` at the next level.

## Design matrix

Symbol: `[A]`
Sources: `suh-ch10 s10 s12 s13; homay-2026 p5`

The [matrix](#matrix) in a [design equation](#design-equation) that shows which [design parameter](#design-parameter) changes which [functional requirement](#functional-requirement).
Mark `X` if a change to the parameter in the column changes the requirement in the row. Mark `0` otherwise.
Use the shape to classify the [design](#design) as an [uncoupled design](#uncoupled-design), a [decoupled design](#decoupled-design), or a [coupled design](#coupled-design).

## Design parameter

Symbol: `DP`
Sources: `suh-ch10 s3 s4 s7 s14 s71; homay-2026 p2 p3 p4 p6 p10 p12`

A primary physical variable in the [physical domain](#physical-domain) that meets one [functional requirement](#functional-requirement).
It is the "how" that answers the "what" of the [functional domain](#functional-domain).

## Design process

Sources: `suh-ch10 s41 s69; homay-2026 p1 p3 p4 p5 p6 p8 p12`

Start with [customer needs](#customer-need). State the problem and build a solution. Use [analysis](#analysis), then check the result against the needs.
In [Axiomatic Design](#axiomatic-design), use [mapping](#mapping), [zigzagging](#zigzagging), and the two [axioms](#axiom).

## Design range

Symbol: `dr`
Sources: `suh-ch10 s15 s17 s19 s22 s74 s75 s80; homay-2026 p4 p9 p10`

The permitted values for a [functional requirement](#functional-requirement).
A [design](#design) meets the [functional requirement](#functional-requirement) if its output stays in that range.

## Diagonal

Sources: `suh-ch10 s70; homay-2026 p5`

A square [matrix](#matrix) with non-zero marks only on the line from top left to bottom right.
A diagonal [design matrix](#design-matrix) shows an [uncoupled design](#uncoupled-design).

## Domain

Sources: `suh-ch10 s3 s4 s6 s7 s14; homay-2026 p2 p3 p4 p5 p6 p7 p8 p9`

One of the areas of [Axiomatic Design](#axiomatic-design).
Each domain has one [characteristic vector](#characteristic-vector). Use [mapping](#mapping) to connect adjacent domains.

## Epistemological

Sources: `homay-2026 p7 p12`

Related to what a designer knows at a given stage of [decomposition](#decomposition).
The paper calls [derived FRs](#derived-fr) epistemological because they come from [design knowledge](#design-knowledge) and earlier choices of [design parameter](#design-parameter).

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
Each domain gives the "how" for the "what" in the domain to its left.

## FR-DP hierarchy

Sources: `suh-ch10 s14 s16 s20 s57; homay-2026 p4 p7`

A [hierarchy](#hierarchy) that pairs [functional requirements](#functional-requirement) with [design parameters](#design-parameter). Designers use [zigzagging](#zigzagging) to build it from the top down.
[Essential FRs](#essential-fr) go at the top. Put [derived FRs](#derived-fr) below them.

## Functional domain

Sources: `suh-ch10 s3 s4 s6 s14 s57; homay-2026 p3 p4 p5 p7 p8 p11 p12`

The second of the [four domains](#four-domains). It contains the [functional requirements](#functional-requirement), which state what the [design](#design) must do.

## Functional requirement

Symbol: `FR`
Sources: `suh-ch10 s3 s4 s6 s8 s14; homay-2026 p1 p3 p7 p11 p12`

One item in the smallest set of independent requirements that states all that the [design](#design) must do.
Each functional requirement in the [functional domain](#functional-domain) has a [design range](#design-range).

## Hierarchy

Sources: `suh-ch10 s14 s16 s20 s57; homay-2026 p4 p7`

A tree with general items at the top and more detail at each lower level.
In [Axiomatic Design](#axiomatic-design), designers use [decomposition](#decomposition) to build the [FR-DP hierarchy](#fr-dp-hierarchy).

## House of Quality

Sources: `homay-2026 p9`

A method that uses a table. Suh suggests it for [problem formulation](#problem-formulation) when you improve an existing [design](#design).

## Ideal design

Sources: `suh-ch10 s71 s72`

A [design](#design) with as many [design parameters](#design-parameter) as [functional requirements](#functional-requirement). It obeys the [Independence Axiom](#independence-axiom).
Refer to [Theorem 4](#theorem-4).

## Identical design

Sources: `suh-ch10 s58`

Two [designs](#design) that meet the same [functional requirements](#functional-requirement) and have the same structure in their [hierarchy](#hierarchy).
Contrast this term with [equivalent design](#equivalent-design).

## Imaginary complexity

Sources: `homay-2026 p11`

Apparent uncertainty that comes from a lack of knowledge of the [design](#design).
Too much detail early in [problem formulation](#problem-formulation) can cause imaginary complexity.

## Independence Axiom

Symbol: `Axiom 1`
Sources: `suh-ch10 s8 s14 s15 s23 s72; homay-2026 p3 p4 p7`

The first [axiom](#axiom) of [Axiomatic Design](#axiomatic-design): keep the [functional requirements](#functional-requirement) independent of each other.
An [uncoupled design](#uncoupled-design) or a [decoupled design](#decoupled-design) obeys this axiom. A [coupled design](#coupled-design) breaks it.

## Induction

Sources: `homay-2026 p5 p6 p12`

A way to draw a general rule from past cases or from counts in a complete set of facts.
The paper says that [problem formulation](#problem-formulation) uses induction and [abduction](#abduction), not [deductive inference](#deductive-inference).

## Information Axiom

Symbol: `Axiom 2`
Sources: `suh-ch10 s8 s14 s15 s73; homay-2026 p3 p4`

The second [axiom](#axiom) of [Axiomatic Design](#axiomatic-design): minimize the [information content](#information-content) of the [design](#design).
Of the designs that obey the [Independence Axiom](#independence-axiom), select the one with the lowest [information content](#information-content). It has the highest [probability of success](#probability-of-success).

## Information content

Symbol: `I`
Sources: `suh-ch10 s8 s14 s15 s73 s75 s80 s81; homay-2026 p8 p13`

For one [functional requirement](#functional-requirement), calculate `I = log2(1 / P)` in [bits](#bit). `P` is the [probability of success](#probability-of-success).
For an [uncoupled design](#uncoupled-design), add the values of `I` for all [functional requirements](#functional-requirement).
If `P` is zero, `I` is infinite and the [design](#design) cannot work.

## Input constraint

Sources: `suh-ch10 s6 s48; homay-2026 p2 p3 p4 p6 p8 p9 p10 p12`

A [constraint](#constraint) from the initial specifications for the task.
Every recommended [design](#design) must obey every input constraint.
During [problem formulation](#problem-formulation), [essential FRs](#essential-fr) absorb input constraints.

## Mapping

Sources: `suh-ch10 s3 s14 s16; homay-2026 p3 p5 p6`

The move from one [domain](#domain) to the adjacent [domain](#domain) on its right.
For each "what" on the left, the designer selects a "how" on the right.

## Matrix

Sources: `suh-ch10 s10 s11 s12 s13 s70; homay-2026 p5`

A rectangular table with numbers or marks in rows and columns.
In [Axiomatic Design](#axiomatic-design), a matrix shows a [design matrix](#design-matrix) or a [concurrent engineering matrix](#concurrent-engineering-matrix).

## Non-substitutable

Sources: `homay-2026 p8 p12`

You cannot remove or replace an [essential FR](#essential-fr) without changing the type of system.
For example, without "stop" or "turn", a road vehicle is no longer a road vehicle.

## Ontological asymmetry

Sources: `homay-2026 p7 p12`

The one-way relation between [essential FRs](#essential-fr) and first-level [design parameters](#design-parameter).
A change to an [essential FR](#essential-fr) changes the [design parameters](#design-parameter) and every lower level.
A change to a [design parameter](#design-parameter) cannot change an [essential FR](#essential-fr).

## Ontological priority

Sources: `homay-2026 p8 p12`

The [essential FRs](#essential-fr) come first in a [design](#design). They set limits on the solutions before you select a [design parameter](#design-parameter).
This priority gives rise to [causal directionality](#causal-directionality) and [ontological asymmetry](#ontological-asymmetry).

## Physical domain

Sources: `suh-ch10 s3 s4 s7 s14 s18 s57; homay-2026 p3 p4 p5 p6 p7 p9`

The third of the [four domains](#four-domains). Its [design parameters](#design-parameter) show how the [design](#design) meets the [functional requirements](#functional-requirement).

## Probability

Symbol: `P`
Sources: `suh-ch10 s15 s19 s73 s74 s75; homay-2026 p3`

A number from 0 to 1 that shows how likely an event is.
In [Axiomatic Design](#axiomatic-design), `P` is the [probability of success](#probability-of-success) for a [functional requirement](#functional-requirement).

## Probability density function

Symbol: `p.d.f.`
Sources: `suh-ch10 s15 s19 s74`

A curve that shows the relative likelihood of values for a [functional requirement](#functional-requirement) in a given [design](#design).
The curve shows the [system range](#system-range). The area under the curve within the [design range](#design-range) is the [common range](#common-range).

## Probability of success

Symbol: `P`
Sources: `suh-ch10 s75; homay-2026 p3`

The [probability](#probability) that a [design](#design) meets a [functional requirement](#functional-requirement) within its [design range](#design-range).
To calculate it, divide the area of the [common range](#common-range) by the area of the [system range](#system-range).

## Problem formulation

Sources: `homay-2026 p1 p2 p3 p4 p5 p6 p7 p8 p9 p10 p11 p12`

The first step of [Axiomatic Design](#axiomatic-design). Use [customer needs](#customer-need) and [input constraints](#input-constraint) to find the smallest set of independent [essential FRs](#essential-fr).
Finish when each [essential FR](#essential-fr) has its [design range](#design-range) and [input constraints](#input-constraint).

## Process design

Sources: `suh-ch10 s13; homay-2026 p4`

The [mapping](#mapping) from [design parameters](#design-parameter) in the [physical domain](#physical-domain) to [process variables](#process-variable) in the [process domain](#process-domain).
Its [design equation](#design-equation) is `{DP} = [B]{PV}`, where `[B]` is the process [design matrix](#design-matrix).

## Process domain

Sources: `suh-ch10 s3 s4 s7; homay-2026 p3`

The fourth of the [four domains](#four-domains). Its [process variables](#process-variable) show how to build the [design parameters](#design-parameter).

## Process variable

Symbol: `PV`
Sources: `suh-ch10 s3 s4 s7 s13; homay-2026 p3`

A primary variable in the [process domain](#process-domain) that makes or controls one or more [design parameters](#design-parameter).
List the process variables in the `{PV}` [characteristic vector](#characteristic-vector).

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

A [design](#design) that keeps its [functional requirements](#functional-requirement) within their [design ranges](#design-range) even when its [design parameters](#design-parameter) change.
To get a robust design, minimize [information content](#information-content). Remove [bias](#bias) and reduce [variance](#variance).

## Solution-contingent

Sources: `homay-2026 p7 p8 p12`

The content of a [derived FR](#derived-fr) comes from an earlier choice of [design parameter](#design-parameter) and its [system constraints](#system-constraint).
Contrast this term with [solution-neutral](#solution-neutral).

## Solution-neutral

Sources: `suh-ch10 s28; homay-2026 p1 p3 p7 p8 p9 p12`

A [functional requirement](#functional-requirement) is solution-neutral when it states what the system must do without naming a solution or [design parameter](#design-parameter).
The paper argues that only [essential FRs](#essential-fr) can be fully solution-neutral.

## Synthesis

Sources: `suh-ch10 s41; homay-2026 p5`

The step in which a designer makes or joins parts to build a candidate solution.
In a [bidirectional design process](#bidirectional-design-process), designers use synthesis and [analysis](#analysis) at the same time.

## System constraint

Symbol: `Csys`
Sources: `suh-ch10 s6 s48; homay-2026 p4 p6 p9 p10`

A [constraint](#constraint) from the operating environment or from a [design parameter](#design-parameter) that you select at a higher level.
System constraints limit the [derived FRs](#derived-fr) at lower levels of [decomposition](#decomposition).

## System range

Symbol: `sr`
Sources: `suh-ch10 s15 s18 s19 s74 s75 s80`

The range of values that a [design](#design) gives for a [functional requirement](#functional-requirement).
A [probability density function](#probability-density-function) shows the system range. The part that overlaps the [design range](#design-range) is the [common range](#common-range).

## Theorem

Sources: `suh-ch10 s37 s71 s72 s81; homay-2026 p4 p9`

A rule that follows by logic from the [axioms](#axiom) of [Axiomatic Design](#axiomatic-design).
The sources list [Theorem 1](#theorem-1), [Theorem 3](#theorem-3), [Theorem 4](#theorem-4), and [Theorem S3](#theorem-s3).

## Theorem 1

Sources: `suh-ch10 s71 s81`

A [theorem](#theorem): A [design](#design) with fewer [design parameters](#design-parameter) than [functional requirements](#functional-requirement) is always a [coupled design](#coupled-design).

## Theorem 3

Sources: `suh-ch10 s72`

A [theorem](#theorem) on slide 72 about a [redundant design](#redundant-design). This design has more [design parameters](#design-parameter) than [functional requirements](#functional-requirement).

## Theorem 4

Sources: `suh-ch10 s72`

A [theorem](#theorem) on slide 72 about an [ideal design](#ideal-design).
An [ideal design](#ideal-design) has as many [design parameters](#design-parameter) as [functional requirements](#functional-requirement). It obeys the [Independence Axiom](#independence-axiom).

## Theorem S3

Sources: `homay-2026 p9`

A [theorem](#theorem): No lower-level [design](#design) decision can correct a wrong first-level [functional requirement](#functional-requirement).

## Triangular

Sources: `suh-ch10 s70; homay-2026 p5`

A square [matrix](#matrix) with non-zero marks only on the [diagonal](#diagonal) and on one side of it.
A triangular [design matrix](#design-matrix) shows a [decoupled design](#decoupled-design).

## Uncoupled design

Sources: `suh-ch10 s12 s15 s22 s67 s73; homay-2026 p3 p5 p9`

A [design](#design) whose [design matrix](#design-matrix) is [diagonal](#diagonal).
Each [design parameter](#design-parameter) changes only its own [functional requirement](#functional-requirement). You can set the [design parameters](#design-parameter) in any order.
An uncoupled design obeys the [Independence Axiom](#independence-axiom).

## V-model

Sources: `suh-ch10 s16`

A V-shaped diagram of how to [design](#design) and build a system.
On the left, start with [customer needs](#customer-need) and build the [FR-DP hierarchy](#fr-dp-hierarchy) from the top down. Set the modules at the bottom. On the right, assemble the physical parts from the bottom up.

## Variance

Sources: `suh-ch10 s74 s81`

A measure of how far values in a [system range](#system-range) spread around the mean.
For a [robust design](#robust-design), remove [bias](#bias) and reduce variance.

## Vector

Sources: `suh-ch10 s3 s4`

An ordered list of items inside braces, for example `{FR}` or `{DP}`.
Each of the [four domains](#four-domains) has one [characteristic vector](#characteristic-vector).

## Zigzagging

Sources: `suh-ch10 s14 s57; homay-2026 p3 p4 p6 p7 p8 p9 p12`

The method of [decomposition](#decomposition) that moves between the [functional domain](#functional-domain) and the [physical domain](#physical-domain).
Select a [design parameter](#design-parameter) for a [functional requirement](#functional-requirement). Return to the [functional domain](#functional-domain) to write its [derived FRs](#derived-fr).
