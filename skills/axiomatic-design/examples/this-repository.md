# Worked example: the axiomatic skills

This example applies Axiomatic Design to the axiomatic skillset in this repository.
The design matrix shows the order in which a maintainer changes parts.

<!-- adx matrix: decoupled -->

# Design: axiomatic skillset

| FR | DP |
|----|----|
| FR1 Give an agent exact theory from sources (answer any term from at most 3 cited notes) | DP1 Knowledge graph: one cited note per idea in `graph/nodes/` |
| FR2 Calculate matrix class, sequence, and bits the same way every time | DP2 The `adx` tool |
| FR3 Guide an agent in all 5 design tasks (formulate, decompose, select, review, explain) | DP3 The five skills in `skills/axiomatic-*` |
| FR4 Show how a skill changes agent output (pass rate with and without each skill) | DP4 Eval cases in each skill's `evals/` |
| FR5 Show a person the theory (one drawing and reading path for each primary idea) | DP5 Drawings, `MAP.md`, and `explorer.html` |

|     | DP1 | DP2 | DP3 | DP4 | DP5 |
|-----|-----|-----|-----|-----|-----|
| FR1 | X   | 0   | 0   | 0   | 0   |
| FR2 | 0   | X   | 0   | 0   | 0   |
| FR3 | X   | X   | X   | 0   | 0   |
| FR4 | 0   | X   | X   | X   | 0   |
| FR5 | X   | 0   | 0   | 0   | X   |

Class: decoupled. Sequence: the graph and the tool in either order, then the skills and drawings, then the eval cases.

Reason for each off-diagonal mark:

- `(FR3, DP1)`: skills point to nodes by file name. Renaming or splitting a node breaks links in a skill.
- `(FR3, DP2)`: skills tell the agent to run `adx.py`. A changed command or output changes what the agent does.
- `(FR4, DP2)`: graders compare an answer with what `adx.py` calculates.
- `(FR4, DP3)`: eval cases check what a skill output contains. A changed record format fails a grader.
- `(FR5, DP1)`: `adx.py` builds `explorer.html` and `INDEX.md` from `nodes/`.

After you edit a node, check skills that link to it and rebuild the graph.
After you edit `adx.py`, check the skills and run the eval cases again.
A change to an eval case or a drawing changes nothing else.

Input constraint: `adx.py` uses only the Python standard library, so any skill runs it where Python is installed.
