# Index

Built by `python3 ../tools/adx.py graph build` from `nodes/`. 100 nodes, 334 typed links.
Reading paths for a person: [MAP.md](MAP.md). Format: [SCHEMA.md](SCHEMA.md).

## source (2)

- [Source: Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation" (2026)](nodes/homay-2026.md): This 14-page paper covers problem formulation in Axiomatic Design. It names first-level FRs essential FRs. It says that they stay solution-neutral and that language models find them hard to select.
- [Source: "Chapter 10, Introduction to Axiomatic Design" (slide deck)](nodes/suh-ch10.md): The deck contains 81 lecture slides from MIT OpenCourseWare. It covers domains, the two axioms, matrices, decomposition, information content, and worked examples.

## axiom (2)

- [Independence Axiom (Axiom 1)](nodes/independence-axiom.md): Keep the functional requirements independent. A design obeys this axiom when a change to one DP keeps each other FR inside its design range.
- [Information Axiom (Axiom 2)](nodes/information-axiom.md): Minimize the information content of the design. Among designs that obey the Independence Axiom, the best design gives the highest probability of success for its FRs.

## concept (31)

- [Axiom, corollary and theorem](nodes/axiom-corollary-theorem.md): An axiom is a basic truth with no counterexample. No one can get an axiom from other laws. Corollaries and theorems come from axioms.
- [Axiomatic Design](nodes/axiomatic-design.md): Axiomatic Design is Nam P. Suh's theory. It checks every design decision against two axioms. It gives design a science base and applies to many fields.
- [Bias and variance](nodes/bias-and-variance.md): Bias and variance show two ways a system range misses its design range. Bias shifts its peak from the target. Variance makes it too wide.
- [Bidirectional design process](nodes/bidirectional-design.md): Designers do analysis of the what and synthesis of the how at the same time. They build the two forms of design knowledge step by step when the map is not direct.
- [Common range](nodes/common-range.md): The common range is the part of the system range inside the design range. Its ratio to the system range gives the probability that the design meets the FR.
- [Complexity](nodes/complexity.md): Complexity measures how hard it is to meet all functional requirements with the necessary certainty. The sources link it to coupling between functional requirements.
- [Concurrent engineering matrix](nodes/concurrent-engineering-matrix.md): The product [C] = [A][B] links functional requirements to process variables. A diagonal or triangular result keeps the requirements independent through the process.
- [Constraint (C)](nodes/constraint.md): A constraint is a limit or condition on permitted design solutions. Constraints come in two types, input and system. They do not need to stay independent.
- [Coupled design](nodes/coupled-design.md): A coupled design has a matrix that is neither diagonal nor triangular. A change to one DP can move two or more FRs. The design breaks the Independence Axiom.
- [Customer attribute (CA)](nodes/customer-attribute.md): A customer attribute states what the customer wants in the customer's words. Customer attributes fill the customer domain and lead to functional requirements.
- [Decoupled design](nodes/decoupled-design.md): A decoupled design has a triangular matrix. Its FRs stay independent when a designer sets the DPs in the order that the triangle gives.
- [Derived FR](nodes/derived-fr.md): A derived FR sits below the first level. It comes from the DP above it. That solution and its system constraints shape the derived FR.
- [Design](nodes/design.md): Design is the work between what a person wants to get and how the person will get it. The definition covers persons in many fields, not only engineers.
- [Design matrix](nodes/design-matrix.md): The design matrix [A] records which DP changes which FR. Its X and 0 pattern sorts a design as uncoupled, decoupled or coupled.
- [Design parameter (DP)](nodes/design-parameter.md): A design parameter states how a design meets an FR. DPs are the key physical variables in the physical domain. They show the selected design solution.
- [Design range](nodes/design-range.md): A design range is the band of values in which an FR counts as met. The designer sets the band as part of the requirement before selecting a solution.
- [Equivalent and identical designs](nodes/equivalent-and-identical-designs.md): Equivalent designs meet the same top-level FRs but use different hierarchies. Identical designs meet the same FRs and use the same hierarchy.
- [Essential FR](nodes/essential-fr.md): An essential FR comes directly from customer needs and input constraints. It is solution-neutral, non-substitutable, and part of a minimum independent set.
- [Four domains of the design world](nodes/four-domains.md): The customer, functional, physical, and process domains hold CAs, FRs, DPs, and PVs. Each pair of adjacent domains maps what to how.
- [FR and DP hierarchy](nodes/fr-dp-hierarchy.md): Zigzagging builds two trees. The functional domain holds the FR tree, and the physical domain holds the DP tree. Each FR has one DP at every level.
- [Functional requirement (FR)](nodes/functional-requirement.md): A functional requirement states what the design must do. The FR set gives the minimum number of independent requirements for all system functions.
- [Ideal design](nodes/ideal-design.md): An ideal design has as many DPs as FRs and obeys the Independence Axiom. Equal counts alone do not make a design ideal.
- [Imaginary complexity](nodes/imaginary-complexity.md): Imaginary complexity is apparent uncertainty, not real uncertainty. The designer's lack of knowledge causes it. Early detail can add to it.
- [Deductive, inductive and abductive inference](nodes/inference-modes.md): A designer uses deductive inference to check a design with the axioms. The designer uses induction and abduction to form the first FRs, with less certainty.
- [Input constraint](nodes/input-constraint.md): A constraint comes with the starting design specifications. Each candidate design must obey it. The paper says that the essential FRs absorb it during problem formulation.
- [Process variable (PV)](nodes/process-variable.md): A process variable is a primary variable in the process domain. It makes or controls one or more DPs.
- [Redundant design](nodes/redundant-design.md): A redundant design has more DPs than FRs. It can obey or break the Independence Axiom. The deck treats excess DPs as a common mistake.
- [Robust design](nodes/robust-design.md): A robust design keeps its FRs inside their design ranges when DPs change. Remove bias and decrease variance to lower information content.
- [System constraint](nodes/system-constraint.md): A system constraint limits lower design levels. It comes from the operating environment or from a DP that the designer selected above.
- [System range](nodes/system-range.md): The system range is the set of values that a design gives for an FR. A probability density function shows that set.
- [Uncoupled design](nodes/uncoupled-design.md): A diagonal design matrix marks an uncoupled design. Each FR changes with one DP, so the designer can set the DPs in any order.

## equation (4)

- [Design equation](nodes/design-equation.md): The design equation states {FR} = [A]{DP}. The FR vector equals the design matrix times the DP vector. Element Aij shows the FRi change from a DPj change.
- [Design knowledge: KW, KH and KD](nodes/design-knowledge.md): Knowledge of what a system must do joins with knowledge of how it works. Each selected DP adds system constraints that limit the next level's requirements.
- [Information content](nodes/information-content.md): The formula I = log2(1/P) gives the information content of one FR, where P is the probability of success. The value uses bits, sums for an uncoupled design, and equals infinity when P is zero.
- [Process design equation](nodes/process-design-equation.md): The equation {DP} = [B]{PV} maps DPs to process variables. Matrix [B] links the DPs to the process variables that make them.

## theorem (2)

- [Theorem 1: too few DPs give a coupled design](nodes/theorem-1-insufficient-dps.md): With fewer DPs than FRs, a design always becomes coupled. The deck calls this count error the first common mistake.
- [Theorem S3: a wrong first level cannot be repaired below](nodes/theorem-s3.md): If the first-level FRs contain an error, no lower-level design decision can repair it. Correct the FR at the top and decompose again.

## method (7)

- [Design process](nodes/design-process.md): The design process has five steps. It starts with customer needs, writes the problem, forms a solution, analyzes the solution, and checks the result against the needs.
- [DP sequence](nodes/dp-sequence.md): Set the DPs in the order of a triangular matrix. Start with the FR whose row has one X, then move down the rows.
- [Acceptance of essential FRs](nodes/fr-acceptance.md): An essential FR is complete when it states the function, its input constraints, and its design range. Record all three during problem formulation.
- [Mapping](nodes/mapping.md): A mapping moves from one domain to the next. For each what on the left, the designer selects a how on the right. The middle and last mappings use matrix equations.
- [Problem formulation](nodes/problem-formulation.md): Problem formulation changes customer needs and input constraints into a minimum set of independent essential FRs. It ends when each FR has a design range.
- [V-model of system design and development](nodes/v-model.md): The V-model moves down from customer needs to an FR-DP hierarchy, maps DPs into modules, then integrates physical parts into the detailed system.
- [Zigzagging](nodes/zigzagging.md): Alternate between the functional and physical domains. Select a DP for an FR, then return to the functional domain and write its derived FRs.

## heuristic (3)

- [The right level of abstraction](nodes/abstraction-level.md): Set the abstraction level that gives independent essential FRs. Too much detail adds a solution; too little detail only restates the customer need.
- [Non-substitutability test](nodes/non-substitutability-test.md): An essential FR changes the system kind when someone removes or swaps its function. Test each candidate by removal and replacement.
- [Solution-neutral](nodes/solution-neutral.md): An FR states what the design must do when no solution term appears. The paper says that full neutrality applies only to essential FRs.

## pitfall (10)

- [Common mistakes made by designers](nodes/common-mistakes.md): The deck closes with five mistakes. They cover too few DPs, a missed decoupled design, too many DPs, no robust design, and work on symptoms instead of FRs.
- [Pitfall: more than one FR in one statement](nodes/compound-fr.md): One FR statement must not hold two requirements. The paper names this mistake as one result of writing a design choice into an FR.
- [Pitfall: FRs taken from user requirements of the system](nodes/frs-from-user-requirements.md): The paper names a formulation error. A designer writes FRs from requirements for the system instead of from the customer needs.
- [Pitfall: a design choice inside an FR](nodes/how-in-what.md): The FR "receive a call over electromagnetic waves" names a selected means. It limits the solution space too early and hides the general FR.
- [Mistake iii: more DPs than FRs](nodes/mistake-excess-dps.md): The design has more DPs than FRs. It is a redundant design, which can keep or break the independence of the FRs.
- [Mistake iv: no robust design](nodes/mistake-not-robust.md): The designer accepts a design without minimizing its information content. The deck says to remove bias and decrease variance.
- [Mistake v: symptoms instead of cause](nodes/mistake-symptoms-not-cause.md): The designer looks at symptoms instead of causes. The deck says to set the FRs and use them to judge the design.
- [Mistake ii: not recognizing a decoupled design](nodes/mistake-unrecognized-decoupled.md): A design matrix can look coupled when its rows and columns use a poor order. Reorder the matrix to find the triangle and the fixed DP order.
- [Pitfall: one coarse FR that repeats the customer's story](nodes/narrative-restatement.md): Too much abstract thinking can leave one FR that restates the customer's story. Split the need into independent functions at the right level.
- [Pitfall: too much detail too early](nodes/premature-detail.md): Early detail hides uncertainty and fixes design choices before the team knows the problem. It can create false confidence and cause costly changes.

## claim (5)

- [Coupling shrinks the design range](nodes/coupling-shrinks-design-range.md): The deck states that coupling decreases the design range and robustness. Each off-diagonal matrix element takes part of the FR variation.
- [Creativity and Axiomatic Design](nodes/creativity.md): The deck states that the axioms raise creativity because a designer removes bad ideas early. The paper states that a creative step can add a new essential FR.
- [Essential FRs do not depend on the designer](nodes/designer-invariance.md): The paper states that different designers get the same essential FRs from the same customer needs and constraints. Their designs can differ, but the first-level problem stays the same.
- [What language models can and cannot do in problem formulation](nodes/llm-limits.md): The paper says that LLMs use induction well and deductive inference with growing skill. They struggle with abduction. They can help with DPs and derived FRs, but they often miss essential FRs.
- [Ontological asymmetry in design decomposition](nodes/ontological-asymmetry.md): A change to an essential FR reaches all lower levels. A change to a DP cannot change the essential FR. The first level sets the whole design.

## example (16)

- [Example: beverage can](nodes/ex-beverage-can.md): The deck asks how many FRs, parts, and DPs an aluminum beverage can has. The book lists about twelve FRs and DPs for three pieces.
- [Example: buying a house](nodes/ex-buying-a-house.md): A family compares three towns against four FRs. Town B needs 1.32 bits, town C needs 5.0 bits, and town A cannot meet one FR.
- [Example: electrical connector](nodes/ex-electrical-connector.md): The deck calls the conventional pin connector a coupled design. A woven connector gives twice the power density and less than 5 % of the insertion force.
- [Example: face seal](nodes/ex-face-seal.md): The deck asks for the face-seal FRs. It says only that the seal has many FRs and that solution-neutral wording must state them.
- [Example: flying object](nodes/ex-flying-object.md): A flying object needs lift, thrust, and maneuver. Landing comes at a lower level after the designer selects a way to give lift.
- [Example: knob on a shaft](nodes/ex-knob-shaft.md): Slides 29 to 31 show a slotted knob on a shaft with a milled flat. They ask which of two designs is better, but give no answer.
- [Example: medical imaging](nodes/ex-medical-imaging.md): Computed tomography, magnetic resonance imaging, and positron emission tomography have nearly the same essential FRs. Their constraints and derived FRs differ.
- [Example: phone and mobile phone](nodes/ex-phone.md): A phone has two essential FRs: receive a call and make a call. Mobility adds a third essential FR. The transmission medium belongs outside the FRs.
- [Example: refrigerator design](nodes/ex-refrigerator.md): The freeze and chill FRs map to two sections without coupling. At the next level, each section becomes decoupled when its fan comes first.
- [Example: refrigerator door](nodes/ex-refrigerator-door.md): The deck shows a vertical refrigerator door and gives no text. The book tests whether food access and low energy loss stay independent.
- [Example: road vehicle](nodes/ex-road-vehicle.md): A road vehicle must go forward, go backward, stop, and turn. Remove one function, and the system is not a road vehicle. Backward motion became useful after the wheel.
- [Example: tank level](nodes/ex-tank-level.md): One essential FR states the tank-level function. It also states the continuous input constraint and a design range from 10 ms to 50 ms.
- [Example: treat cancer](nodes/ex-treat-cancer.md): Liu sees biology, drug design, and public health as three problems. The paper treats them as three DPs for one first-level FR: treat cancer.
- [Example: shaping of hydraulic tubes](nodes/ex-tube-bending.md): A tube-bending machine has two FRs and needs two DPs. Roller rotation bends the tube, and the groove profile keeps the cross-section circular.
- [Example: van seat assembly](nodes/ex-van-seat.md): One FR changes with ten linkage lengths, and the seat span must equal 340 mm. The deck compares the usual sensitivity method with a robust design that sets span change to zero.
- [Example: xerography machine and machine cluster](nodes/ex-xerography-cluster.md): Three slides show a modular machine, a two-machine cluster, and a xerography printing machine. The deck gives no FRs for them.

## figure (11)

- [Table: the concurrent engineering matrix [C] = [A][B]](nodes/fig-concurrent-engineering-table.md): Six combinations of [A] and [B] give six forms of [C]. Cases 1, 3, and 4 keep [C] diagonal or triangular. The other cases make [C] full.
- [Figure: one change moves two system ranges](nodes/fig-coupling-shrinks-range.md): One DP change moves the system range of FR1 into its design range. The same change moves the system range of FR2 out of its design range.
- [Table: what the four domains hold in six fields](nodes/fig-domain-table.md): The table lists CAs, FRs, DPs, and PVs for manufacturing, materials, software, organizations, systems, and business.
- [Figure: how essential FRs emerge and are decomposed](nodes/fig-essential-fr-emergence.md): Step 1 maps business-domain needs to essential FRs. Steps 2, 4, and 6 map each essential FR to a DP. Steps 3, 5, and 7 return to derived FRs.
- [Figure: the four domains](nodes/fig-four-domains.md): Four domains run from left to right. Three mappings connect the customer, functional, physical, and process domains, and each pair has a what and a how.
- [Figure: three towns against four design ranges](nodes/fig-house-ranges.md): Each house FR has a design-range band and system-range bars for towns A, B, and C. The figure gives each information content in bits.
- [Figure: how design knowledge grows from level to level](nodes/fig-knowledge-growth.md): Selected DPs add system constraints at each level. The constraints limit the knowledge that states what the design must do at the next level.
- [Figure: three forms of the design matrix](nodes/fig-matrix-forms.md): Three 3 by 3 design matrices show uncoupled, decoupled, and coupled designs. Their forms set the order for changes to design parameters.
- [Figure: design range, system range and common range](nodes/fig-ranges.md): A band marks the permitted values of one FR. A density curve shows the design output. The curve area inside the band is the common range.
- [Figure: system design and development as a V](nodes/fig-v-model.md): Ten stations form a V. The left arm builds the FR-DP hierarchy from the top. The bottom sets modules. The right arm joins physical parts from the bottom.
- [Figure: zigzagging between the FR tree and the DP tree](nodes/fig-zigzag.md): An FR tree and a DP tree sit side by side. Numbered arrows set the order. First map a level of FRs to DPs. Then write child FRs from each selected DP.

## bridge (7)

- [The human gate at the essential FRs](nodes/human-gate.md): An agent recommends essential FRs. A person confirms them before decomposition. The paper says that this step needs abduction and that lower levels cannot repair its errors.
- [Constraints in a software project](nodes/sw-constraints.md): In software, budgets, deadlines, and mandated platforms act as input constraints. Each selected DP adds system constraints that limit lower derived FRs.
- [Signs of coupling in code](nodes/sw-coupling-signals.md): Software signs can point to a coupled design. Use each sign to prompt a design matrix, then base the finding on evidence.
- [Reading a design matrix for software](nodes/sw-design-matrix.md): At (FR, DP), an X means that a DP change can move the FR outside its design range. Support each X with code, test, or history evidence.
- [The four domains in a software project](nodes/sw-domains.md): Software maps customer needs to FRs, FRs to DPs, and DPs to PVs. Each domain answers a different design question.
- [Information content for software choices](nodes/sw-information-content.md): In software, a service level objective sets a design range. Test data sets a system range. Teams can compare candidates by information content.
- [How Axiomatic Design works with the other review skills](nodes/sw-related-lenses.md): The design matrix shows where FRs change together. Information hiding and action order can show how an X appears and how to remove it.
