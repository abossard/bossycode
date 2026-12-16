---
id: coupled-design
type: concept
title: Coupled design
summary: A coupled design has a matrix that is neither diagonal nor triangular. A change to one DP can move two or more FRs. The design breaks the Independence Axiom.
sources: suh-ch10 s12 s15 s21 s23 s24 s71; homay-2026 p5 p8
skills: axiomatic-decompose axiomatic-review
---

Slide 12 classifies "All other design matrices" as coupled. This includes every matrix that is neither diagonal nor triangular. Slide 15 shows a coupled design for two FRs:

```
| FR1 |   | X X | | DP1 |
| FR2 | = | X X | | DP2 |
```

The paper gives a three-by-three example in equation 3. A diagonal matrix is uncoupled, a triangular matrix is decoupled, and "otherwise, the design is coupled" (page 5).

```
| X X 0 |
| X X X |
| 0 X X |
```

In a coupled design, no order of DP settings lets you meet all FRs one at a time. Slide 21 shows how a change can move the system range for FR1 toward its design range but move it away for FR2. Refer to [coupling shrinks the design range](coupling-shrinks-design-range.md).

A coupled design breaks the [Independence Axiom](independence-axiom.md).

[Theorem 1](theorem-1-insufficient-dps.md) states that a design with fewer DPs than FRs is always coupled (slide 71).

The deck uses the [conventional electrical connector](ex-electrical-connector.md) as an example. Slide 23 asks what is wrong and states: "It violates the Independence Axiom ... It is a coupled design." Slide 24 gives a different design, the woven connector.

Before you call a design coupled, check if you can reorder the matrix to form a triangle. The triangle gives the order for setting the DPs. Refer to [DP sequence](dp-sequence.md).

The paper warns that coupling among the [essential FRs](essential-fr.md) "propagates irreversibly through the decomposition" (page 8). Refer to [ontological asymmetry](ontological-asymmetry.md).

For signs of a coupled design in code, refer to [coupling signals in software](sw-coupling-signals.md).

## Links

- violates: [Independence Axiom](independence-axiom.md)
- judged-by: [design matrix](design-matrix.md)
- leads-to: [coupling shrinks the design range](coupling-shrinks-design-range.md), [complexity](complexity.md)
- contrasts-with: [decoupled design](decoupled-design.md)
