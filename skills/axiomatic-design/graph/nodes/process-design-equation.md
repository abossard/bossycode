---
id: process-design-equation
type: equation
title: Process design equation
summary: The equation {DP} = [B]{PV} maps DPs to process variables. Matrix [B] links the DPs to the process variables that make them.
sources: suh-ch10 s13 s70
---

Slide 13, "Design of Processes", gives the equation that maps the physical domain to the process domain:

```
{DPs} = [B] {PVs}
```

The deck states: "[B] is the design matrix that defines the characteristics of the process design and is similar in form to [A]."

In this equation, the [design parameters](design-parameter.md) play the role that FRs play in the [design equation](design-equation.md). They state what the process must make. The [process variables](process-variable.md) state how to make it.

Like [A], [B] can be diagonal, triangular, or full. Slide 70 lists these three forms for [B].

The two equations form a chain:

```
{FRs} = [A] {DPs}
{DPs} = [B] {PVs}
```

The product [A][B] is the [concurrent engineering matrix](concurrent-engineering-matrix.md). It shows whether a product design and a process design fit together.

## Links

- contrasts-with: [design equation](design-equation.md)
- requires: [design parameter](design-parameter.md), [process variable](process-variable.md)
- part-of: [concurrent engineering matrix](concurrent-engineering-matrix.md)
