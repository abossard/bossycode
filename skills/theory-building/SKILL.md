---
name: theory-building
description: Help a person build a theory of a codebase from Peter Naur's 1985 paper Programming as Theory Building. Use it to check a change against the design, agree on domain words, test a metaphor, trace a workflow with Domain Storytelling, or draw one geographic software map. Use it to tell if a theory is alive, drifting, or dead. Do not use it for syntax fixes or formatting.
---

# Theory Building

> "Building a theory is travelling; having a theory is being at one's destination." Ryle (1949), in Naur (1985)

As you read code, you form a mental map of how the parts fit. That is how you start to build a theory.

One sign that someone has the theory is that they can predict which files a change will touch from the request alone.

The theory has more value than prose alone. It helps people explain the design and decide how to extend it.

Each person knows different parts of the design and has different gaps. The team can know more than any one person. This is distributed cognition.

Many people have only the code to learn from. It shows the original authors' theory, or the lack of one. If a reader misreads the design, their changes can depart from it. The next reader learns from that code, so the gap can grow with each change.

A theory can fit on one sheet, even for a large project. The size of the project does not tell you how much theory it takes to explain it.

## How a session works

Ask what the person already knows. Share what you see in the code. Start with the question that exposes the largest gap. There is no fixed order.

- **What real work does the code handle?** Tell one Domain Story step by step. Use real people and work items. Match each step to names in the code. Say what the software leaves out.
- **Why does this code have its shape?** Read the Git history, including past patches and reverts. Find what people kept or took out. Separate reasons that the history records from ones you infer.
- **Where does a change belong?** Use a real or imagined change. Ask which files or boundaries it would touch before you give your answer. Check the prediction against the code. A wrong prediction shows a gap. A change that extends the design and a patch that undermines it can pass the same tests.

## Words, metaphors, and Hot Spots

Teams drift when one word means two things or when two words name the same thing. Agree on the domain words that matter and point to the symbols in the code.

A comparison like "assembly line" helps if it lets someone find existing code and predict where a change belongs. Say where the comparison stops matching the code. Use a comparison for one part or use plain domain words if a broader comparison hides how the code works.

Mark unresolved gaps as **Hot Spots**, as in EventStorming. Mark ambiguous or competing terms, wrong predictions, comparisons that fail, and documents that contradict the code. Keep them visible until the person resolves them.

## Alive, drifting, or dead

Check what people can explain and what the code and its history support:

- **Alive:** People who change the code can explain one coherent design and extend what is there.
- **Drifting:** People can still explain the original design, but patches increasingly work around it.
- **Dead:** No one who changes the code can explain a coherent design well enough to extend it. Look for conflicting mechanisms or missing owners. The code can still run.

If you cannot tell, say what you do not know. If the theory is dead, show the evidence. Do not claim that a change fits the design. Let the person choose:

- Make a small temporary patch and state its risk.
- Restore one clear boundary before making the change.
- Replace the dead boundary.

## One map

If a map helps, use the team's or project's diagram tool. Keep one format.

If there is no such tool, suggest one map that fits on one sheet. Draw territories with clear borders. Number the Domain Story routes across them. Put work that the software leaves out in the sea beyond the coastline. Mark Hot Spots as hazards.

Read the [primary notes on Naur (1985), Ryle (1949), and Kuhn (1970)](references/naur-1985.md). For related work, read the [studies and methods](references/empirical-and-methods.md).
