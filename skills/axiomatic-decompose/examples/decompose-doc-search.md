# Worked example: decomposing documentation search

This example takes a sample design through two levels of `axiomatic-decompose`.
It shows a decoupled level, a system constraint, and an upward check that adds a mark to level 1.

<!-- adx matrix: decoupled, decoupled, decoupled -->

# Design: documentation search

The docs team lead confirmed these essential FRs.
Input constraint C1: the search runs inside the existing docs server, with no new service.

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

Why (FR3, DP1): a ranking function that scores more fields takes longer per query. Size the index after you fix the ranking function.

System constraints:
- C2 (from DP3): the full index fits inside the 2 GB memory of the docs server.
- C3 (from DP1): the index stores title, headings, and body as separate fields.

FR1 and FR3 need no more design decisions at this level. FR2 does.

## Level 2 under FR2 / DP2

Because you selected an indexer on each publish, write its derived FRs:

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

Why (FR2.3, DP2.2): the swap replaces full segments, so segment size sets the swap design.

## Check upward

DP2.2 puts one segment per page into the index.
A query reads many small segments, which increases query time for FR3.
Because that effect crosses from FR2 into FR3, add `X` at `(FR3, DP2)` in the level 1 design matrix.

|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | 0   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | X   | X   | X   |

Class: decoupled with the same sequence.
Fix the ranking function and the segment layout before you size the index and measure against 200 ms.

If the new mark sat at `(FR2, DP3)`, FR2 and FR3 would form a loop.
You would then find the cause and change a DP to remove one mark.
