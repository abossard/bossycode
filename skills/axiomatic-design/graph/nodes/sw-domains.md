---
id: sw-domains
type: bridge
title: The four domains in a software project
summary: Software maps customer needs to FRs, FRs to DPs, and DPs to PVs. Each domain answers a different design question.
sources: bridge; suh-ch10 s4
skills: axiomatic-design axiomatic-formulate axiomatic-decompose axiomatic-review
---

This node gives our reading. The deck gives software one row in its [table of domains](fig-domain-table.md). The row lists software attributes, program output, input variables or modules, and subroutines, machine code, and compilers. That row gives too little detail, so this node adds the reading below.

| Domain | In a software project | Where to find it |
|--------|-----------------------|------------------|
| Customer ([CA](customer-attribute.md)) | What the customer or the business wants, in their own words. | Tickets, interviews, complaints, goals. |
| Functional ([FR](functional-requirement.md)) | What the software must do, seen from outside, with a range that says when it is done. | Acceptance criteria, service level objectives, contract tests. |
| Physical ([DP](design-parameter.md)) | The thing that we choose so that the FR holds: a module, an interface, a data structure, an algorithm, a parameter. | Code structure, schemas, configuration. |
| Process ([PV](process-variable.md)) | What produces and runs the DP: source files, the build and deploy pipeline, infrastructure, the team that owns it. | Repository layout, pipeline definitions, ownership files. |

Three tests tell the domains apart.

- An FR stays true after a rewrite. If the statement stays true after a team rebuilds the system in another language and architecture, it is an FR. If the rewrite removes it, the item is a DP or [derived FR](derived-fr.md).
- An FR starts with a verb, and a DP is a noun. "Reject a request that carries no valid token" is an FR. "The token validator" is the DP.
- A team can swap a DP. If two different candidates can meet the FR, each candidate is a DP. The team then makes a design decision.

A user story is usually a CA. It often holds a means in its text ("as a user I want a dropdown so that..."). The part after "so that" states the need. The dropdown is a candidate DP, and [problem formulation](problem-formulation.md) sets it aside.

The DP-to-PV mapping often matters in software. A module that three teams must change together has a coupled [process matrix](process-design-equation.md). The same holds when the module ships only with another service. The code design can still look clean.

## Links

- interprets: [four domains](four-domains.md), [customer attribute](customer-attribute.md), [functional requirement](functional-requirement.md), [design parameter](design-parameter.md), [process variable](process-variable.md)
- requires: [solution-neutral FRs](solution-neutral.md)
