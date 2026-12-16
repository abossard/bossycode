# Worked example: the axiomatic skills

Use the design matrix to find the order in which a maintainer can change the axiomatic skills and their supporting files.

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

Class: decoupled. Set the graph and the tool in either order. Then set the skills and drawings, followed by the evaluation cases.

Reason for each off-diagonal mark:

- `(FR3, DP1)`: Skills link to nodes by file name. If you rename or split a node, you break those links.
- `(FR3, DP2)`: Skills tell the agent to run `adx.py`. If the command or its output changes, the agent acts differently.
- `(FR4, DP2)`: Graders compare the answer with the result from `adx.py`.
- `(FR4, DP3)`: Evaluation cases check the output of a skill. If the record format changes, a grader reports a failure.
- `(FR5, DP1)`: `adx.py` builds `explorer.html` and `INDEX.md` from `nodes/`.

After you edit a node, check the skills that link to it and rebuild the graph.
After you edit `adx.py`, check the skills and run the evaluation cases again.
A change to an evaluation case or a drawing changes no other part.

Input constraint: `adx.py` uses only the Python standard library. Any skill can run it on a system with Python.
