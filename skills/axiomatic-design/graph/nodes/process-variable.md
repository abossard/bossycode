---
id: process-variable
type: concept
title: Process variable (PV)
summary: A process variable is a primary variable in the process domain. It makes or controls one or more DPs.
sources: suh-ch10 s4 s7 s13
---

Slide 7 gives the definition: "Process variables (PVs) are the key variables (or other equivalent term in the case of software design, etc.) in the process domain that characterizes the process that can generate the specified DPs."

PVs belong to the last of the [four domains](four-domains.md). The [design parameters](design-parameter.md) state what to make. The PVs state how to make it.

Slide 4 gives examples of PVs by field:

| Field | Process variables |
|-------|-------------------|
| Manufacturing | process variables that can control design parameters (DPs) |
| Materials | processes |
| Software | sub-routines, machine codes, compilers, modules |
| Organization | people and other resources that can support the programs |
| Systems | resources (human, financial, materials, etc.) |
| Business | human and financial resource |

The [process design equation](process-design-equation.md) links DPs and PVs (slide 13):

```
{DPs} = [B] {PVs}
```

The [concurrent engineering matrix](concurrent-engineering-matrix.md) joins the two equations. It shows whether the product and process designs together keep the FRs independent.

## Links

- part-of: [four domains](four-domains.md)
- requires: [design parameter](design-parameter.md)
