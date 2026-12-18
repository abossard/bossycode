# Worked example: decomposing documentation search

Use `axiomatic-decompose` to work through two levels. Check the decoupled design and its system constraints. Then check if a child DP adds a mark to level 1.

<!-- adx matrix: decoupled, decoupled, decoupled -->

# Design: documentation search

The lead of the documentation team confirmed these essential FRs.
Input constraint C1: Run search on the existing documentation server. Add no new service.

## Level 1

| Requirement | Design choice |
|----|----|
| Find the right page (top 5 for 90 % of 200 test queries) | Ranking function over title, headings, and body |
| Show published changes (within 5 minutes) | Indexer that runs on each publish |
| Answer quickly (p95 less than 200 ms) | Inverted index held in memory |

| Requirement | Ranking function | Indexer | In-memory index |
|-----|-----|-----|-----|
| Find the right page | X | 0 | 0 |
| Show published changes | 0 | X | 0 |
| Answer quickly | X | 0 | X |

Class: decoupled. Set the ranking function and indexer in either order. Then set the in-memory index.

Why the ranking function changes answer time: Scoring more fields takes longer per query.

System constraints:
- In-memory index: Fit the full index in the server's 2 GB of memory.
- Ranking function: Store the title, headings, and body in separate fields.

Only the indexer needs another design decision at this level.

## Inside the indexer

The indexer runs each time someone publishes a change. Derive these FRs from that choice:

| Requirement | Design choice |
|----|----|
| Notice a published change (within 1 minute) | Publish hook of the docs build |
| Rebuild index entries (within 3 minutes) | One index segment per page |
| Switch to new entries (0 failed queries during switch) | Atomic swap of the segment pointer |

| Requirement | Publish hook | Page segment | Pointer swap |
|-------|-------|-------|-------|
| Notice a published change | X | 0 | 0 |
| Rebuild index entries | 0 | X | 0 |
| Switch to new entries | 0 | X | X |

Class: decoupled. Set the publish hook and page segment in either order. Then set the pointer swap.

Why the page segment changes the switch: The swap replaces whole segments. Set the swap for the size of a segment.

## Check upward

The indexer puts one segment per page in the index.
The search reads many small segments to answer a query. This takes longer.
Mark that the indexer can change how quickly the search answers.

| Requirement | Ranking function | Indexer | In-memory index |
|-----|-----|-----|-----|
| Find the right page | X | 0 | 0 |
| Show published changes | 0 | X | 0 |
| Answer quickly | X | X | X |

Class: decoupled, with the same sequence.
Set the ranking function and segment layout before you size the index. Then measure query time against the 200 ms limit.

If the in-memory index also changes how soon published changes appear, the two needs form a loop.
To break that loop, find the cause and change a DP to remove one mark.
