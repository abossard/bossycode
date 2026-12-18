---
name: theory-building
description: Help a person build a theory of a codebase from Peter Naur's 1985 paper Programming as Theory Building. Use it to check a change against the design, agree on domain words, test a metaphor, trace a workflow with Domain Storytelling, or draw one geographic software map. Use it to tell if a theory is alive, drifting, or dead. Do not use it for syntax fixes or formatting.
---

# Learn why the code has its shape

| Start with | Finish with |
|------------|-------------|
| A question about the code | An answer that helps the team say where a change belongs |

## Find the gap in the team's understanding

Ask what the person already knows. Share what you see in the code. Start with the question that exposes the largest gap. There is no fixed order.

- **What real work does the code handle?** Tell one Domain Story step by step. Use real persons and work items. Match each step to names in the code. Say what the software leaves out.
- **Why does this code have its shape?** Read the Git history, including past patches and reverts. Find what the authors kept or removed. Separate reasons in the history from reasons that you infer.
- **Where does a change belong?** Use a real or imagined change. Ask which files or boundaries it would touch before you give your answer. Check the prediction against the code.

## Agree on the words

Agree on the domain words that matter. Point to the symbols in the code. Check if one word means two things or two words name the same thing.

Test a comparison if the team uses one. Check if it helps someone find the code and predict where a change belongs. Say where it stops matching the code. Use a comparison for one part, or use plain domain words.

## Record open points

Mark unresolved gaps as **Hot Spots**, as in EventStorming. Mark ambiguous or competing terms, wrong predictions, comparisons that fail, and documents that contradict the code. Keep them visible until the person resolves them.

## Check if the design still guides changes

Compare what the team knows with the code and its history. Say if the design is [alive, drifting, or dead](references/theory.md#alive-drifting-or-dead). Look for conflicting mechanisms or missing owners.

If you cannot tell, state what you do not know. If the theory is dead, show the evidence. Do not claim that a change fits the design. Give the person these options:

- Make a small temporary patch and state its risk.
- Restore one clear boundary before making the change.
- Replace the dead boundary.

## One map

If a map helps, use the team's or project's diagram tool. Keep one format.

If there is no such tool, suggest one map that fits on one sheet. Draw territories with clear borders. Number the Domain Story routes across them. Put work that the software leaves out in the sea beyond the coastline. Mark Hot Spots as hazards.

## References

Read [what a theory gives the team](references/theory.md) for the concepts. Refer to the [primary notes](references/naur-1985.md) and [studies and methods](references/empirical-and-methods.md) for the sources.
