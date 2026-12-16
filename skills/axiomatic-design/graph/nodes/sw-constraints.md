---
id: sw-constraints
type: bridge
title: Constraints in a software project
summary: In software, budgets, deadlines, and mandated platforms act as input constraints. Each selected DP adds system constraints that limit lower derived FRs.
sources: bridge
skills: axiomatic-formulate axiomatic-decompose
---

This is our application of [constraints](constraint.md) to software.

An [input constraint](input-constraint.md) comes with the task. Examples include a budget, deadline, language or platform rule, regulation, compatible interface, and team size. The paper includes input constraints in the first FRs. Its [tank level example](ex-tank-level.md) shows one.

Some input constraints apply to one FR ("continuously", "within 50 ms"). Others apply to the whole design ("under 500 dollars a month"). Write the first type in the FR and list the second type beside the FRs.

A [system constraint](system-constraint.md) comes from a design choice. If the design says "PostgreSQL holds the orders", the lower levels must use transactions, a schema, and a connection limit. Record each system constraint with the DP that introduces it. If you replace that DP, drop its constraints and derive the [lower-level FRs](derived-fr.md) again.

How to tell a constraint from an FR:

| Question | FR | Constraint |
|----------|----|-----------|
| Does it get a DP of its own? | Yes, one. | No. Every DP is checked against it. |
| Must it be independent of the others? | Yes. | No. The deck says that constraints need not be independent. |
| What happens in the matrix? | It is a row. | If written as a row, the row is nearly full. |

Total cost, memory size, and delivery date are constraints. Each part contributes, but no single part sets the total. A requirement like "respond within 200 ms" can be either type. It is an FR if one DP meets it. It is a constraint if all DPs share the budget.

A mandated technology is an input constraint, not an FR. "Must run on the existing Kubernetes cluster" limits the DPs. Keep it outside the FRs so that they stay [solution-neutral](solution-neutral.md).

## Links

- interprets: [constraint](constraint.md), [input constraint](input-constraint.md), [system constraint](system-constraint.md)
- requires: [the four domains in software](sw-domains.md)
- fixes: [how inside what](how-in-what.md)
