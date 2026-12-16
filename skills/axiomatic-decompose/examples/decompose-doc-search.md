# Worked example: decomposing documentation search

Use `axiomatic-decompose` to work through two levels. Check the decoupled design and its system constraints. Then check if a child DP adds a mark to level 1.

<!-- adx matrix: decoupled, decoupled, decoupled -->

# Design: documentation search

The lead of the documentation team confirmed these essential FRs.
Input constraint C1: Run search on the existing documentation server. Add no new service.

## Level 1

| FR | DP |
|----|----|
| FR1 Return pages that answer a query (right page in top 5 for 90 % of 200 test queries) | DP1 Ranking function over title, headings, and body |
| FR2 Show a published change in results (within 5 minutes) | DP2 Indexer that runs on each publish |
| FR3 Answer a query without a noticeable wait (p95 less than 200 ms) | DP3 Inverted index held in memory |

|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | 0   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | X   | 0   | X   |

Class: decoupled. Sequence: DP1 and DP2 in either order, then DP3.

Why (FR3, DP1): Scoring more fields takes longer per query. Set the ranking function before you size the index.

System constraints:
- C2 (from DP3): Fit the full index in the server's 2 GB of memory.
- C3 (from DP1): Store the title, headings, and body in separate fields.

Only FR2 needs another design decision at this level.

## Level 2 under FR2 / DP2

The indexer runs each time someone publishes a change. Derive these FRs from that choice:

| FR | DP |
|----|----|
| FR2.1 Notice a published change (within 1 minute) | DP2.1 Publish hook of the docs build |
| FR2.2 Rebuild index entries of the changed page (within 3 minutes) | DP2.2 One index segment per page |
| FR2.3 Switch queries to the new entries (0 failed queries during switch) | DP2.3 Atomic swap of the segment pointer |

|       | DP2.1 | DP2.2 | DP2.3 |
|-------|-------|-------|-------|
| FR2.1 | X     | 0     | 0     |
| FR2.2 | 0     | X     | 0     |
| FR2.3 | 0     | X     | X     |

Class: decoupled. Sequence: DP2.1 and DP2.2 in either order, then DP2.3.

Why (FR2.3, DP2.2): The swap replaces whole segments. Design the swap for the size of the segments that it replaces.

## Check upward

DP2.2 puts one segment per page in the index.
The search reads many small segments to answer a query. This takes longer (FR3).
The DP for FR2 now changes FR3, so add `X` at `(FR3, DP2)` in the level 1 design matrix.

|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | 0   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | X   | X   | X   |

Class: decoupled, with the same sequence.
Set the ranking function and segment layout before you size the index. Then measure query time against the 200 ms limit.

If you put the new mark at `(FR2, DP3)`, FR2 and FR3 would form a loop.
To break that loop, find the cause and change a DP to remove one mark.
