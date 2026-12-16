---
id: sw-domains
type: bridge
title: The four domains in a software project
summary: Software maps customer needs to FRs, FRs to DPs, and DPs to PVs. Each domain answers a different design question.
sources: bridge; suh-ch10 s4
skills: axiomatic-design axiomatic-formulate axiomatic-decompose axiomatic-review
---

The deck gives software one row in its [table of domains](fig-domain-table.md). It lists software attributes, program output, input variables or modules, and subroutines, machine code, and compilers. Our table adds detail for software projects.

| Domain | In a software project | Where to find it |
|--------|-----------------------|------------------|
| Customer ([CA](customer-attribute.md)) | What the customer or the business wants, in their own words. | Tickets, interviews, complaints, goals. |
| Functional ([FR](functional-requirement.md)) | What the software must do, seen from outside, with a range that says when it is done. | Acceptance criteria, service level objectives, contract tests. |
| Physical ([DP](design-parameter.md)) | The thing that we choose so that the FR holds: a module, an interface, a data structure, an algorithm, a parameter. | Code structure, schemas, configuration. |
| Process ([PV](process-variable.md)) | What produces and runs the DP: source files, the build and deploy pipeline, infrastructure, the team that owns it. | Repository layout, pipeline definitions, ownership files. |

Three checks help separate FRs from DPs:

- Ask whether the statement still applies after a rewrite in another language and architecture. If it does, it states a function. If the rewrite removes it, it states a DP or a [derived FR](derived-fr.md).
- State an FR with a verb and name a DP with a noun. "Reject a request that carries no valid token" is an FR. "The token validator" is the DP.
- Ask whether two choices can meet the same FR. Each is a candidate DP. The team selects one.

A user story usually states a CA. It often names a solution ("as a user I want a dropdown so that..."). The part after "so that" states the need. The dropdown is a candidate DP. Set it aside during [problem formulation](problem-formulation.md).

The mapping from DPs to PVs often matters in software. If three teams must change a module together, the [process matrix](process-design-equation.md) is coupled. The same applies if the module can ship only with another service. The code can still look clean.

## Links

- interprets: [four domains](four-domains.md), [customer attribute](customer-attribute.md), [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [process variable](process-variable.md)
- requires: [solution-neutral FRs](solution-neutral.md)
