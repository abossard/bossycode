---
name: axiomatic-decompose
description: Design from agreed requirements with Axiomatic Design. Choose one design parameter per functional requirement, write the design matrix at every level, keep it uncoupled or decoupled, and decompose by zigzagging. Use when turning requirements into an architecture, module boundaries, interfaces, a data model or a work breakdown, when deciding the order in which to build, tune or migrate parts, or when a planned design should be checked for coupling before it is built.
---

# Decompose by zigzagging

A design is acceptable when each FR can be met through its own DP without disturbing the others. Check that at every level before going deeper, because a coupling found late means redoing everything below it.

Read [the one-page core](../../axiomatic/CORE.md) first, unless it is already in this conversation. Paths are relative to this file. The shell starts in the user's project, so resolve a path before running it. `adx` below stands for `python3 ../../axiomatic/tools/adx.py`.

## Steps

1. **Start from confirmed FRs.** Take the essential FRs, their ranges and the constraints from a formulation record. When there is none, or its status is not confirmed, run `axiomatic-formulate` first. With `unconfirmed` FRs, design one level and say that it is provisional. Done when the FR list for this level is fixed.

2. **Zig: choose one DP for each FR.** Name each DP as a noun: the thing that will be built, chosen or set so that its FR holds. Where several candidates could serve, list them and choose with `axiomatic-select` unless one is plainly best. Done when every FR has exactly one DP and every DP has an FR.

3. **Fill in the matrix.** For each cell ask: when this DP changes, can this FR leave its range? Write X, 0, or `?` when nobody checked. Give the reason for every X off the diagonal. Done when every cell has a mark.

4. **Classify.** Run `adx matrix <file>` on the record. Uncoupled: go on. Decoupled: write the sequence into the record, because it is the order in which the parts must be built, tuned and changed. Coupled: repair it in step 5 before going deeper.

5. **Repair a coupled level.** Try the cheaper repair first.
   1. Remove one mark. The tool names the smallest set of marks that couple the level. Find what in the design causes that effect, and redefine the DP so that the effect goes away, for example by hiding the shared decision behind an interface.
   2. Add or split a DP when two FRs depend on the same one.
   3. Choose a different DP for one of the FRs.
   4. When no set of DPs works, the FRs may not be independent. Take that question back to the person who confirmed them.

   Done when the tool reports uncoupled or decoupled, or when the record names the coupling that stays, the reason, and who accepted it.

6. **Zag: write the next level.** For each pair whose DP cannot be built as it stands, ask: now that this DP is chosen, what must it do? The answers are the derived FRs of that pair. Record the system constraints that the DP puts on its children. Run steps 2 to 5 on each set of children. Done when every DP at the bottom can be implemented without another design decision.

7. **Check upward.** When a child DP of one branch affects a child FR of another branch, the parent matrix needs an X in that cell. Add it and classify the parent again. Done when every effect across branches shows in the parent matrix and every level still passes.

## Record

```markdown
# Design: <name>

## Level 1

| FR | DP |
|----|----|
| FR1 <statement> (<design range>) | DP1 <noun> |

|     | DP1 | DP2 |
|-----|-----|-----|
| FR1 | X   | 0   |
| FR2 | X   | X   |

Class: decoupled. Sequence: DP1, then DP2.
Why (FR2, DP1): <reason and evidence>
System constraints: C2 (from DP1): <what the lower levels must respect>

## Level 2 under FR1 / DP1
```

Number children with a dot: FR1.1 and DP1.1 belong to FR1 and DP1.

## Read when

- How to read an X for software, and which evidence counts: [reading a design matrix for software](../../axiomatic/graph/nodes/sw-design-matrix.md).
- A worked decomposition over two levels: [the refrigerator from the deck](../../axiomatic/graph/nodes/ex-refrigerator.md) and [a documentation search](../../axiomatic/examples/decompose-doc-search.md).
- The numbers of FRs and DPs differ: [Theorem 1](../../axiomatic/graph/nodes/theorem-1-insufficient-dps.md), [redundant design](../../axiomatic/graph/nodes/redundant-design.md).
- Teams, repositories or pipelines must also stay independent: write the matrix of DPs against PVs and run `adx product`, see [the concurrent engineering matrix](../../axiomatic/graph/nodes/concurrent-engineering-matrix.md).

## Work with the other skills

When a repair adds or moves a module boundary, check the new interface with `ousterhout-review`. When an X exists because of shared state or the order of effects, use `simplicity-review`.
