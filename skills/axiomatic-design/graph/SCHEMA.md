# Graph schema

The graph describes Axiomatic Design from two sources, one idea per file.
Authors edit only the files in `nodes/`.
Run `python3 ../tools/adx.py graph build` to produce `INDEX.md`, `graph.json`, and `explorer.html`. Do not edit those files directly.

## A node

Save each node at `nodes/<id>.md`. In its `id`, use lowercase and separate words with hyphens.

```markdown
---
id: decoupled-design
type: concept
title: Decoupled design
summary: A design whose design matrix is triangular. The FRs stay independent when you set the DPs in the order of the triangle.
sources: suh-ch10 s12 s15 s22; homay-2026 p5
---

Two or three short paragraphs in strict ASD-STE100.

## Links

- is-a: [design matrix](design-matrix.md)
- satisfies: [Independence Axiom](independence-axiom.md)
- requires: [DP sequence](dp-sequence.md)
```

Put one `key: value` pair per line in the header, with no nested keys.

| Key | Rule |
|-----|------|
| `id` | Same as the file name. |
| `type` | One of the types below. |
| `title` | The name that a person looks up. |
| `summary` | One line, at most 220 characters, that stands alone in the index. |
| `sources` | Entries split by `;`. Each entry has a source key and its locators. |
| `skills` | Optional. Skills that use this node, split by spaces. |

## Worked examples

Name each need and part in the text and in tables. In a table of effects, use `Need` for the first column, `X` for an effect, and `0` for no effect.
The start page draws its first diagram from the first effects table in [the refrigerator example](nodes/ex-refrigerator.md).
Put labels from the slides under `## Source notation`, before `## Links`. The explorer shows that section on request.

## Types

| Type | Holds |
|------|-------|
| `source` | One of the two PDF documents. |
| `axiom` | One of the two axioms. |
| `concept` | A term and its meaning. |
| `equation` | A formula and how to read it. |
| `theorem` | A result that follows from the axioms. |
| `method` | Steps that a designer does. |
| `heuristic` | A check or question that helps a designer judge. |
| `pitfall` | A mistake that the sources warn about. |
| `claim` | A position that a source argues for. |
| `example` | A worked case from a source. |
| `figure` | A redrawn picture or table from a source. |
| `bridge` | Our reading for software, not in the sources. |

## Sources

| Key | Document | Locator |
|-----|----------|---------|
| `suh-ch10` | "Chapter 10: Introduction to Axiomatic Design", an MIT OpenCourseWare presentation after Suh 2001. | `s1` to `s81`, the PDF slide number. A span is `s20-s22`. |
| `homay-2026` | Aydin Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation", arXiv:2605.25735v1, 25 May 2026. | `p1` to `p14`. |
| `suh-2001` | N. P. Suh, "Axiomatic Design: Advances and Applications", Oxford University Press, 2001. Used only where the presentation points to the book. | Free text, for example `ex1.3`. |
| `bridge` | This repository. | None. |

A `bridge` node cites `bridge` and links to source nodes with `interprets`.
Every other node cites at least one source document. Include only what the cited sources support.

## Links

Write each link as a normal Markdown link to another node file.
Write typed links under `## Links` as `- <relation>: [text](<id>.md)`.
Inline links count as untyped `mentions`.
Write each link once in the node that points to the other node. The build adds the reverse link.

| Relation | Read as |
|----------|---------|
| `is-a` | This is a type of that. |
| `part-of` | This is one piece of that. |
| `maps-to` | This maps to that in the next domain. |
| `requires` | This needs that. |
| `satisfies` | This obeys that axiom or rule. |
| `violates` | This breaks that axiom or rule. |
| `judged-by` | That check tells if this holds. |
| `leads-to` | This causes that. |
| `fixes` | This repairs that. |
| `refines` | This tells the same thing more accurately. |
| `contrasts-with` | Compare this next to that. |
| `illustrates` | This example shows that idea. |
| `depicts` | This figure draws that idea. |
| `interprets` | This software note reads that idea for software. |
| `supports` | This gives evidence for that claim. |
| `disputes` | This argues against that claim. |

## Figures

Embed a drawing with `![alt](../../visuals/<name>.svg)`. Use a Markdown table if the source figure is a table.
Redraw each visual in `../visuals/`. Do not copy images from the PDFs.

## Writing rules

- Use strict ASD-STE100 in each node body and `summary`.
- Use only Axiomatic Design terms from [GLOSSARY.md](../GLOSSARY.md) as domain exceptions.
- Use double quotes and give the locator when the exact words of a source matter.
- Keep the body to 60 lines or less. Split the node if it needs more lines.
- Use no em dashes.
- Record any source typo under "Deck erratum".

## Check

```bash
python3 ../tools/adx.py graph lint
python3 ../tools/adx.py stelint nodes/*.md
python3 ../tools/adx.py glossary ../GLOSSARY.md
```

`graph lint` checks headers, types, relations, source locators, links, drawings, em dashes, and line limits.
`stelint` checks sentence length, paragraph length, active voice, and approved ASD-STE100 words.

To check exact quotations against your copies of the two PDFs, run:

```bash
python3 ../tools/quote_check.py --deck ch10_axiomatic.pdf --paper 2605.25735v1.pdf
```

The script looks for each phrase in double quotes on the cited slides or pages.
For slides that contain only an image, compare the text by eye and add a row to `quotes-checked-by-eye.tsv`.
