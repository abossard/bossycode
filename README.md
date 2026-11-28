# bossycode

Design skills for coding agents, in one plugin.

| Skill | Use it to |
|-------|-----------|
| [axiomatic-design](skills/axiomatic-design/SKILL.md) | Explain Axiomatic Design from cited notes, and pick the right skill below. |
| [axiomatic-formulate](skills/axiomatic-formulate/SKILL.md) | Turn needs into a minimum set of independent requirements, with ranges, before any design. |
| [axiomatic-decompose](skills/axiomatic-decompose/SKILL.md) | Choose one design parameter per requirement and check the design matrix at every level. |
| [axiomatic-select](skills/axiomatic-select/SKILL.md) | Choose between candidates by their probability of meeting the requirements, in bits. |
| [axiomatic-review](skills/axiomatic-review/SKILL.md) | Find where an existing design couples requirements, and propose the smallest repair. |
| [ousterhout-review](skills/ousterhout-review/SKILL.md) | Review architecture for deep modules and information hiding. |
| [simplicity-review](skills/simplicity-review/SKILL.md) | Review code for data, calculations, actions and effect timing. |
| [stop-slop](skills/stop-slop/SKILL.md) | Write text that a person can read at normal speed. |

## Install

### Claude Code

```bash
claude plugin marketplace add abossard/bossycode
claude plugin install bossycode@bossycode
```

Then ask, for example: `/bossycode:axiomatic-review Why does every change to the retry settings break something else?`

### GitHub Copilot CLI

```bash
copilot plugin install abossard/bossycode
```

The Copilot CLI command has not been tried yet. See [issue 10](https://github.com/abossard/bossycode/issues/10).

For other agents, load a skill file and keep the `axiomatic/` and `stop-slop/` folders next to `skills/`, because the skills link into them.

## The axiomatic skillset

Axiomatic Design, by Nam P. Suh, judges a design by two axioms. Keep the functional requirements independent. Among the designs that do, prefer the one most likely to meet them. [One page](axiomatic/CORE.md) holds the terms.

```mermaid
flowchart LR
    needs([Needs]) --> F[axiomatic-formulate]
    F -- "a person confirms<br/>the first FRs" --> D[axiomatic-decompose]
    D -- "several candidates" --> S[axiomatic-select]
    S -- "chosen DPs" --> D
    code([Existing design<br/>or code]) --> R[axiomatic-review]
    R -- "X through<br/>an interface" --> O[ousterhout-review]
    R -- "X through shared<br/>state or timing" --> G[simplicity-review]
    D -. "new module<br/>boundary" .-> O
    R -- "report" --> W[stop-slop]
```

The five skills share four things in [`axiomatic/`](axiomatic/):

- **A knowledge graph** in [`graph/`](axiomatic/graph/): 100 small notes, one idea each, with typed links between them and a citation to the slide or page that each comes from. Start with [the map](axiomatic/graph/MAP.md), which gives reading paths, or look things up in [the index](axiomatic/graph/INDEX.md). The notes that read the theory for software are marked as ours.
- **Drawings** in [`visuals/`](axiomatic/visuals/): the figures of the sources, redrawn as SVG that reads in light and dark mode.
- **A tool**, [`tools/adx.py`](axiomatic/tools/adx.py): classifies a design matrix and gives the order of work, computes information content, asks questions about requirement statements, and checks and queries the graph. It needs only Python.
- **Worked examples** in [`examples/`](axiomatic/examples/). Each carries a line that states what the tool prints for it, and the test suite checks that line.

Each skill has eval cases in its `evals/` folder, in the layout that skill-creator describes for `claude plugin eval`. Run it from a skill's folder, or from the repository with `--eval-dir skills/<skill>/evals`. So far the cases were run by subagents and not by that command.

### Study the theory

Read [the map](axiomatic/graph/MAP.md). It starts with the principles in twelve sentences and then gives six reading paths. Or browse the notes and drawings by their links at https://abossard.github.io/bossycode/. A workflow rebuilds that page from the notes on every push to `main`. The same page is in the checkout as `axiomatic/graph/explorer.html`. The page holds all its data and loads only its fonts from the web.

### Use the tool

```bash
python3 axiomatic/tools/adx.py matrix design.md      # class, sequence, and the marks that couple
python3 axiomatic/tools/adx.py info options.md       # bits per candidate, and the best one
python3 axiomatic/tools/adx.py frlint requirements.md
python3 axiomatic/tools/adx.py graph search "design range"
```

The tool reads Markdown tables, so a table in a design document is also its input. A design matrix is a table of X and 0 with FRs as rows and DPs as columns:

```markdown
|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | X   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | 0   | X   | X   |
```

The output, shortened:

```
class     decoupled (satisfies the Independence Axiom when the DPs are set in sequence)
sequence  1. DP2   2. DP1, DP3
```

### Check the repository

```bash
python3 -m unittest discover -s axiomatic/tools -p 'test_*.py'
```

The tests use the worked cases of the sources as fixtures: the matrices of the refrigerator example, the table of the concurrent engineering matrix, and the house example with its 1.32 and 5.0 bits. They also lint the graph, check that the built index is current, and run the tool on the examples.

With your own copies of the two PDFs, `python3 axiomatic/tools/quote_check.py --deck <deck.pdf> --paper <paper.pdf>` checks that every quotation in a note stands on a slide or page that the note cites. On 2026-11-28 it found 186 of 205 quotations. The other 19 come from slides that hold only an image or scrambled text, and were compared by eye.

## Does it work?

Partly shown. A first round ran each of five cases once with its skill and once without. With the skills 34 of 34 graded statements passed, without them 31 of 34. Only the requirements case clearly separated the two: 3 requirements and a stop for confirmation, against 21 requirements and no question. In three cases the model did as well without a skill, and the skills cost about 57 % more tokens and made answers longer. [The eval record](axiomatic/evals/README.md) has the numbers, the limits of the run, and what was changed afterwards.

## Sources

The knowledge graph restates two documents and cites them by slide and page. Neither PDF is in this repository, and the drawings are redrawn, not copied.

- "Chapter 10: Introduction to Axiomatic Design", a slide deck from MIT OpenCourseWare that draws on N. P. Suh, *Axiomatic Design: Advances and Applications*, Oxford University Press, 2001.
- Aydin Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation", arXiv:2605.25735v1, 25 May 2026.

## Where the other skills come from

| Skill | Copied from | Changes |
|-------|-------------|---------|
| `ousterhout-review`, `simplicity-review` | [abossard/virtucon](https://github.com/abossard/virtucon) at `764e51a`, where they belong to the `minime` plugin | None. |
| `stop-slop`, with [`stop-slop/`](stop-slop/) holding its references and checker | [abossard/stop-slop](https://github.com/abossard/stop-slop) at `066a629`, a fork of [Hardik Pandya's stop-slop](https://github.com/hvpandya/stop-slop) | Four link paths in `SKILL.md` point to `stop-slop/` instead of the repository root, and one link in `references/examples.md` points back to the skill. |

If you also have the `minime` or `stop-slop` plugin installed, the same skill appears once per plugin, under each plugin's name.

## License

[MIT](LICENSE). The stop-slop files keep [their own MIT notice](stop-slop/LICENSE).
