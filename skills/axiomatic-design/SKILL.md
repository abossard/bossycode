---
name: axiomatic-design
description: Explain and apply Suh's Axiomatic Design from a cited knowledge graph that covers functional requirements and design parameters, the Independence and Information Axioms, design matrices, zigzagging, and essential and derived FRs. Use when the user names axiomatic design or one of these terms, asks why requirements interfere with each other or how to judge a design objectively, wants a design carried from needs to a chosen solution, or when it is unclear which of the axiomatic skills fits.
---

# Axiomatic Design

Axiomatic Design judges a design by two axioms: keep the functional requirements independent, and among the designs that do, prefer the one most likely to meet them. The knowledge for it sits in a graph of small cited notes, built from an MIT slide deck after Suh's 2001 book and from Homay's 2026 paper on problem formulation.

Read [the one-page core](../../axiomatic/CORE.md) before anything else, unless it is already in this conversation. Paths in this skill are relative to this file. The shell starts in the user's project, so resolve a path before running it.

## Route the request

| The user wants | Do |
|----------------|----|
| Needs turned into requirements, or a requirement list cleaned up | `axiomatic-formulate` |
| Requirements turned into an architecture, module boundaries or an order of work | `axiomatic-decompose` |
| A choice between candidate designs, libraries, vendors or settings | `axiomatic-select` |
| A verdict on an existing design, diff or codebase | `axiomatic-review` |
| To understand the theory | Explain, below |
| A design from needs to a chosen solution | The whole run, below |

## Explain

1. Find the notes. Search with `python3 ../../axiomatic/tools/adx.py graph search <words>`, or scan [the index](../../axiomatic/graph/INDEX.md). Read each node that bears on the question, then follow its typed links one step with `graph neighbors <id>`. Done when the nodes read cover every term in the question.
2. Answer from the nodes. Say what the source says and cite it the way the node does: "deck, slide 22" or "Homay 2026, page 8". Use the source's own worked example when the question involves numbers. Show the node's drawing when it has one: the files are in `../../axiomatic/visuals/`.
3. Keep the voices apart. A `bridge` node is this repository's reading for software, so introduce it as ours. Where the deck only asks a question, or the paper argues a claim without measuring it, say that.

Done when every statement about the theory traces to a node read in this session, and anything else is marked as your own.

A person who wants to study the subject reads [the map](../../axiomatic/graph/MAP.md), which gives reading paths through the graph, or opens `../../axiomatic/graph/explorer.html` in a browser.

## The whole run

1. `axiomatic-formulate`, which ends at the human gate. Continue only with FRs that a person confirmed.
2. `axiomatic-decompose`, level by level.
3. `axiomatic-select` at each level where more than one set of DPs passes Axiom 1.
4. `axiomatic-review` on the result when it will be built on an existing codebase.

Keep one design record across the steps, so that each step reads the tables that the step before it wrote.

## When the graph is wrong or incomplete

Edit the node, or add one in the format of [the schema](../../axiomatic/graph/SCHEMA.md). Then run `graph lint` and `graph build` with the tool. A new statement about the theory needs a source and a locator. A reading of ours goes in a `bridge` node.
