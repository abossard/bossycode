---
name: axiomatic-design
description: Tell about and apply Suh's Axiomatic Design from cited notes on functional requirements, design parameters, the Independence Axiom, the Information Axiom, design matrices, zigzagging, essential FRs, and derived FRs. Use when a user names Axiomatic Design or one of these terms, asks why requirements interfere, asks how to judge a design, wants a full design from customer needs, or does not know which axiomatic skill fits.
---

# Axiomatic Design

| The person wants | Use |
|------------------|-----|
| Customer needs turned into functional requirements | `axiomatic-formulate` |
| Functional requirements turned into an architecture or build order | `axiomatic-decompose` |
| A selection from candidate designs | `axiomatic-select` |
| A review of an existing design or code | `axiomatic-review` |
| All of it | Use the four skills in that order. Move past formulate only after a person confirms the first requirements. |

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice and simple tenses only.
- Write one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words. Use [GLOSSARY.md](GLOSSARY.md) for permitted Axiomatic Design terms.
- For saved text files, run `python3 tools/adx.py stelint <file>` (resolve the path relative to this file).

## Answering about the theory

Answer from what you know at the length that the question needs. Use the notes only for facts that you cannot guess:

- **Citations.** Each note in [the index](graph/INDEX.md) cites the MIT presentation slide or Homay 2026 page. Search notes with `python3 tools/adx.py graph search <words>` (resolve the path relative to this file).
- **Homay 2026 terms.** Check [essential FR](graph/nodes/essential-fr.md), [derived FR](graph/nodes/derived-fr.md), and [Theorem S3](graph/nodes/theorem-s3.md).
- **Software notes.** Notes whose names start with `sw-` hold our reading for software. Label them as ours, not the sources.
- **Open questions in the presentation.** The presentation asks about the beverage can, the knob, and the mayor of Boston with no answer. Tell the user that and add no answer.

Cite a slide or page only when the person asks for sources. A person who wants to study reads [the map](graph/MAP.md) and [GLOSSARY.md](GLOSSARY.md).
