# Worked example: the axiomatic skills

Use the design matrix to find the order in which a maintainer can change the axiomatic skills and their supporting files.

<!-- adx matrix: decoupled -->

# Design: axiomatic skillset

| Requirement | Design choice |
|----|----|
| Give an agent facts from sources (answer any term from at most 3 cited notes) | Knowledge graph: one cited note per idea in `graph/nodes/` |
| Calculate matrix class, sequence, and bits the same way every time | The `adx` tool |
| Guide an agent in all 5 design tasks (formulate, decompose, select, review, explain) | The five skills in `skills/axiomatic-*` |
| Show how a skill changes agent output (pass rate with and without each skill) | Eval cases in each skill's `evals/` |
| Show a person the theory (one drawing and reading path for each primary idea) | Drawings, `MAP.md`, and `explorer.html` |

| Requirement | Knowledge graph | Tool | Skills | Eval cases | Explorer |
|-----|-----|-----|-----|-----|-----|
| Give an agent facts from sources | X | 0 | 0 | 0 | 0 |
| Give the same calculations every time | 0 | X | 0 | 0 | 0 |
| Guide agents in design tasks | X | X | X | 0 | 0 |
| Show how a skill changes agent output | 0 | X | X | X | 0 |
| Show a person the theory | X | 0 | 0 | 0 | X |

Class: decoupled. Set the graph and the tool in either order. Then set the skills and drawings, followed by the evaluation cases.

Reason for each off-diagonal mark:

- **Knowledge graph → Guide agents:** Skills link to nodes by file name. If you rename or split a node, you break those links.
- **Tool → Guide agents:** Skills tell the agent to run `adx.py`. If the command or its output changes, the agent acts differently.
- **Tool → Check agent output:** Graders compare the answer with the result from `adx.py`.
- **Skills → Check agent output:** A grader reports a failure if a skill changes its record format.
- **Knowledge graph → Show the theory:** `adx.py` builds `explorer.html` and `INDEX.md` from `nodes/`.

After you edit a node, check the skills that link to it and rebuild the graph.
After you edit `adx.py`, check the skills and run the evaluation cases again.
A change to an evaluation case or a drawing changes no other part.

Input constraint: `adx.py` uses only the Python standard library. The axiomatic skills run it from `axiomatic-design`.
