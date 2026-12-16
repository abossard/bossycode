---
id: fig-domain-table
type: figure
title: Table: what the four domains hold in six fields
summary: The table lists CAs, FRs, DPs, and PVs for manufacturing, materials, software, organizations, systems, and business.
sources: suh-ch10 s4
skills: axiomatic-design
---

The [four domains](four-domains.md) apply beyond machines. Read one row at a time to see what to specify in each domain for that field.

| Field | Customer domain {CAs} | Functional domain {FRs} | Physical domain {DPs} | Process domain {PVs} |
|-------|-----------------------|-------------------------|-----------------------|----------------------|
| Manufacturing | Attributes that consumers desire | Functional requirements specified for the product | Physical variables that can satisfy the functional requirements | Process variables that can control the design parameters |
| Materials | Desired performance | Required properties | Microstructure | Processes |
| Software | Attributes desired in the software | Output specification of the program code | Input variables, algorithms, modules, program code | Subroutines, machine code, compilers, modules |
| Organization | Customer satisfaction | Functions of the organization | Programs, offices or activities | People and other resources that can support the programs |
| Systems | Attributes desired of the overall system | Functional requirements of the system | Machines, components, subcomponents | Resources (human, financial, materials and so on) |
| Business | Return on investment | Business goals | Business structure | Human and financial resources |

In each row, a cell states what to achieve. The cell immediately to its right states how to achieve it. The software row shows the deck's view of programs. For more detail, see [software domains](sw-domains.md).

**What is redrawn.** Slide 4 uses Table 1.1 from Suh 2001. The version above keeps every row and column, uses shorter phrases in some cells, and writes out "ROI".

## Links

- depicts: [four domains](four-domains.md), [customer attribute](customer-attribute.md), [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [process variable](process-variable.md)
