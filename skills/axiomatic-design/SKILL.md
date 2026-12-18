---
name: axiomatic-design
description: Tell about and apply Suh's Axiomatic Design from cited notes on functional requirements, design parameters, the Independence Axiom, the Information Axiom, design matrices, zigzagging, essential FRs, and derived FRs. Use when a user names Axiomatic Design or one of these terms, asks why requirements interfere, asks how to judge a design, wants a full design from customer needs, or does not know which axiomatic skill fits.
---

# Axiomatic Design

Start with [the visual guide](graph/explorer.html) to see what happens when one part has more than one job.

## Choose what you want to do

| What you want to do | Where to go |
|---------------------|-------------|
| Say what the system must do | `axiomatic-formulate` |
| Pick one way to meet each need | `axiomatic-decompose` |
| Choose what is most likely to work | `axiomatic-select` |
| Find what one change can break | `axiomatic-review` |
| Ask how the method works | [Answer a question about the method](#answer-a-question-about-the-method) |

For the full process, use the specialist skills in table order. Ask a person to confirm the first requirements before you design.

## Answer a question about the method

1. Start with [the overview](CORE.md). For more detail, use [the map](graph/MAP.md) or [the index](graph/INDEX.md).
2. To find a note, run `python3 tools/adx.py graph search <words>` from the directory of this file.
3. Check the source at the top of the note. Notes with names that start with `sw-` give this repository's reading.
4. If a source gives no answer, say so. The [slide deck note](graph/nodes/suh-ch10.md) lists its limits.
5. Follow the [answer rules](WRITING.md). Cite slides or pages only on request.
