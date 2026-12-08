---
id: sw-constraints
type: bridge
title: Constraints in a software project
summary: In software, budgets, deadlines, and mandated platforms act as input constraints. Each selected DP adds system constraints that limit lower derived FRs.
sources: bridge
skills: axiomatic-formulate axiomatic-decompose
---

This node gives our reading of [constraints](constraint.md) for software.

An [input constraint](input-constraint.md) comes with the task. Common examples include a budget, deadline, language or platform rule, regulation, compatible interface, and team size. The paper says that the first FRs absorb the input constraints. Its [tank level example](ex-tank-level.md) puts one inside an FR.

In practice, one input constraint can attach to one FR ("continuously", "within 50 ms"). Another can limit the whole design ("under 500 dollars a month"). Put the first type inside the FR, and list the second type beside the FRs.

A [system constraint](system-constraint.md) comes from a choice. If the design says "PostgreSQL holds the orders", every lower level must use transactions, a schema, and a connection limit. Record each system constraint with the DP that adds it. When the team replaces that DP, its constraints end. The team must work out the [derived FRs](derived-fr.md) below it again.

How to tell a constraint from an FR:

| Question | FR | Constraint |
|----------|----|-----------|
| Does it get a DP of its own? | Yes, one. | No. Every DP is checked against it. |
| Must it be independent of the others? | Yes. | No. The deck says that constraints need not be independent. |
| What happens in the matrix? | It is a row. | If written as a row, the row is nearly full. |

Total cost, memory size, and delivery date fail the first question. No single part gives them, and every part adds to them. They are constraints. A requirement like "respond within 200 ms" can be either type. It acts as an FR when one DP meets it. It acts as a constraint when all DPs share the budget.

A mandated technology is an input constraint, not an FR. "Must run on the existing Kubernetes cluster" limits the DPs. Keep it outside the FRs so that they stay [solution-neutral](solution-neutral.md).

## Links

- interprets: [constraint](constraint.md), [input constraint](input-constraint.md), [system constraint](system-constraint.md)
- requires: [the four domains in software](sw-domains.md)
- fixes: [how inside what](how-in-what.md)
