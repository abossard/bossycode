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

Use strict ASD-STE100:

- Use active voice and simple tenses.
- Write one topic per sentence.
- Use at most 20 words per procedural sentence and 25 per descriptive sentence.
- Use at most 6 sentences per paragraph and 3 words per noun cluster.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words and the terms in [GLOSSARY.md](GLOSSARY.md).
- For saved text, run `python3 tools/adx.py stelint <file>` from the directory of this file.

## Answering about the theory

Give a direct answer. Use the notes to check facts that you do not know:

- **Citations.** Each note in [the index](graph/INDEX.md) cites a slide from the MIT presentation or a page from Homay 2026. Run `python3 tools/adx.py graph search <words>` from the directory of this file.
- **Homay 2026 terms.** Check [essential FR](graph/nodes/essential-fr.md), [derived FR](graph/nodes/derived-fr.md), and [Theorem S3](graph/nodes/theorem-s3.md).
- **Software notes.** File names that start with `sw-` mark our interpretation for software. Attribute it to us, not to the sources.
- **Open questions in the presentation.** The presentation gives no answers about the beverage can, the knob, or the mayor of Boston. Say that the questions are open.

Cite slides or pages only on request. For more information, refer to [the map](graph/MAP.md) and [GLOSSARY.md](GLOSSARY.md).
