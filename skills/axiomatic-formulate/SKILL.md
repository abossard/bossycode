---
name: axiomatic-formulate
description: Turn needs into a minimum set of independent, solution-neutral functional requirements with design ranges and constraints, before any design starts (Axiomatic Design problem formulation). Use when starting a spec, PRD, RFC, feature or system design, when a requirement list names technologies or mixes what with how, when requirements are vague, overlapping or too many, or when the user asks what a system must do.
---

# Formulate the problem

The first FRs decide everything below them. If they are wrong, no later design decision repairs the error, and the two axioms cannot help yet, because they judge a design only once the FRs exist. So this step is judgement about what the customer needs, and the person who owns the need has the last word.

Read [the one-page core](../../axiomatic/CORE.md) first, unless it is already in this conversation. Paths are relative to this file. The shell starts in the user's project, so resolve a path before running it.

## Steps

1. **Sort the input.** Copy each sentence of the request and give it one tag: `need` (something the customer wants to be true), `input constraint` (a bound that comes with the task), `means` (a proposed solution: a technology, a screen element, an architecture), or `unknown`. Keep the customer's words. In a user story the need is the part after "so that". Done when every sentence has one tag.

2. **Draft the essential FRs.** For each need write what must be achieved: start with a verb, one function per statement, no means. Give each FR its design range and the input constraints that belong to it alone. List the constraints that bound the whole design separately. Move every means to the parked list as a candidate DP. Done when every need is covered by an FR and every FR answers a need.

3. **Test every FR.**

   | Test | Question | When it fails |
   |------|----------|---------------|
   | Identity | Without this FR, is the result still the thing that was asked for? | It is not essential. Drop it or park it. |
   | Neutral | Would the statement survive a rebuild with a different technology? | Park the means and restate the FR. |
   | Single | Can one half be met without the other? | Split it. |
   | Independent | Can this FR be met while each other FR is not? | Merge the two, or find the FR behind both. |
   | Bounded | Is there a range that says when it is met? | Ask for it and record an open question. |
   | Level | Does it repeat the whole request, or exist only because of an assumed solution? | Too coarse: split the need. Too fine: it is derived, so park it. |

   Then run `python3 ../../axiomatic/tools/adx.py frlint <draft file>` and treat each line as a question. Done when every FR has an answer to all six tests or an open question.

4. **Reduce to the minimum set.** Remove an FR that follows from another FR plus a solution. Merge duplicates. Move a bound that every part must respect, such as total cost, to the constraints. Done when removing any FR that is left would change what the system is.

5. **Gate.** Show the record. Put first the questions whose answers would change an FR, and say which FRs rest on a guess about intent. Ask the person to confirm or correct the FRs, and stop. When nobody can answer, set the status to `unconfirmed` and stop after the record. Done when the status line says who confirmed, or says `unconfirmed`.

## Record

```markdown
# Problem: <name>

## Needs
- CA1: "<the customer's words>"

## Essential FRs
Status: proposed | confirmed by <who> | unconfirmed

| FR  | Statement | Design range | From | Basis |
|-----|-----------|--------------|------|-------|
| FR1 | <verb ...> | <bounds>    | CA1  | stated |

## Constraints
- C1 (input): <bound on the whole design>

## Parked means
- "<proposed solution>": candidate DP for FR1

## Open questions
1. <question whose answer would change an FR>
```

Basis is `stated` when the customer said it, `inferred` when it follows from something stated, and `guessed` when it is your best explanation of what they want. A `guessed` FR always has an open question.

## Read when

- Unsure whether an FR is essential or derived: [essential FR](../../axiomatic/graph/nodes/essential-fr.md), [the flying object](../../axiomatic/graph/nodes/ex-flying-object.md), where landing is derived from lift.
- Unsure whether something is an FR or a constraint: [constraints in software](../../axiomatic/graph/nodes/sw-constraints.md).
- A test fails and the fix is not obvious: [pairs of weak and better FRs](../../axiomatic/examples/formulate-pairs.md).
- A full record to copy the shape from: [account recovery](../../axiomatic/examples/formulate-account-recovery.md).
- Why the gate exists: [the human gate](../../axiomatic/graph/nodes/human-gate.md).
