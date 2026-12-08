# bossycode

Design skills for coding agents in one plugin.
All skill text and output rules obey strict ASD-STE100, with permitted Axiomatic Design terms listed in [GLOSSARY.md](GLOSSARY.md).

| Skill | Use it to |
|-------|-----------|
| [axiomatic-design](skills/axiomatic-design/SKILL.md) | Tell about Axiomatic Design from cited notes and select the right skill below. |
| [axiomatic-formulate](skills/axiomatic-formulate/SKILL.md) | Turn customer needs into a minimum set of independent functional requirements with design ranges. |
| [axiomatic-decompose](skills/axiomatic-decompose/SKILL.md) | Select one design parameter per functional requirement and check the design matrix at every level. |
| [axiomatic-select](skills/axiomatic-select/SKILL.md) | Select from candidate designs by probability of success, measured in bits. |
| [axiomatic-review](skills/axiomatic-review/SKILL.md) | Find coupling in an existing design or codebase and recommend the smallest repair. |
| [ousterhout-review](skills/ousterhout-review/SKILL.md) | Review architecture for deep modules and information hiding. |
| [simplicity-review](skills/simplicity-review/SKILL.md) | Review code for data, calculations, actions, and effect order. |
| [stop-slop](skills/stop-slop/SKILL.md) | Write text that a person reads at normal speed in strict ASD-STE100. |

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

We have not tested this Copilot CLI command yet. Refer to [issue 10](https://github.com/abossard/bossycode/issues/10).

### Other agents, with the skills CLI

```bash
npx -y skills add abossard/bossycode --skill '*' -a claude-code -a codex -a github-copilot -y
npx skills update
```

The first command copies each folder under `skills/` into `.agents/skills/` in the project, and the second fetches newer versions.
Each skill folder holds every file that it links to and runs, so one skill installed alone works.
Install one skill with `--skill axiomatic-review`, for example.

## The axiomatic skillset

Axiomatic Design, by Nam P. Suh, judges a design by two axioms.
Keep the functional requirements independent.
Among designs that do, select the candidate most likely to meet them.
[One page](skills/axiomatic-design/CORE.md) summarizes the method, and [GLOSSARY.md](GLOSSARY.md) lists every permitted Axiomatic Design term from the two PDF sources (not shared publicly).

```mermaid
flowchart LR
    needs([Needs]) --> F[axiomatic-formulate]
    F -- "a person confirms<br/>the first FRs" --> D[axiomatic-decompose]
    D -- "multiple candidates" --> S[axiomatic-select]
    S -- "selected DPs" --> D
    code([Existing design<br/>or code]) --> R[axiomatic-review]
    R -- "X through<br/>an interface" --> O[ousterhout-review]
    R -- "X through shared<br/>state or timing" --> G[simplicity-review]
    D -. "new module<br/>boundary" .-> O
    R -- "report" --> W[stop-slop]
```

The five axiomatic skills share five resources in [`axiomatic-design`](skills/axiomatic-design/):

- **A glossary** in [`GLOSSARY.md`](skills/axiomatic-design/GLOSSARY.md): 85 Axiomatic Design terms checked against the presentation or research paper, each written in strict ASD-STE100 with cross-references. Identical copies sit at the repository root and inside each of the five axiomatic skills.
- **A knowledge graph** in [`graph/`](skills/axiomatic-design/graph/): 100 small notes with typed links and slide or page citations. Start with [the map](skills/axiomatic-design/graph/MAP.md) or search [the index](skills/axiomatic-design/graph/INDEX.md). Software notes (`sw-*`) mark our own reading.
- **Drawings** in [`visuals/`](skills/axiomatic-design/visuals/): redrawn SVG figures for light and dark mode.
- **A tool**, [`tools/adx.py`](skills/axiomatic-design/tools/adx.py): classifies a design matrix, calculates information content, checks FR statements, checks `GLOSSARY.md`, checks ASD-STE100 prose, and builds the graph. It uses only the Python standard library, and all five axiomatic skills carry identical copies.
- **Worked examples** in each skill's `examples/` folder, checked automatically by the test suite.

Each skill keeps eval cases in its `evals/` folder for `claude plugin eval`.
Run them from a skill folder or with `--eval-dir skills/<skill>/evals`.

### Study the theory

Read [the map](skills/axiomatic-design/graph/MAP.md) and [GLOSSARY.md](GLOSSARY.md).
Or browse the notes and drawings at https://abossard.github.io/bossycode/.
A GitHub Actions workflow rebuilds that page from `nodes/` on every push to `main`.
The same self-contained page sits in `skills/axiomatic-design/graph/explorer.html`.

### Use the tool

```bash
python3 skills/axiomatic-design/tools/adx.py matrix design.md      # class, sequence, and coupling marks
python3 skills/axiomatic-design/tools/adx.py info options.md       # bits per candidate and winner
python3 skills/axiomatic-design/tools/adx.py frlint requirements.md
python3 skills/axiomatic-design/tools/adx.py glossary skills/axiomatic-design/GLOSSARY.md
python3 skills/axiomatic-design/tools/adx.py stelint skills/axiomatic-design/SKILL.md
python3 skills/axiomatic-design/tools/adx.py graph search "design range"
```

The tool reads Markdown tables directly from design files.
Write a design matrix as a table of `X` and `0` with FRs as rows and DPs as columns:

```markdown
|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | X   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | 0   | X   | X   |
```

Shortened output:

```
class     decoupled (satisfies the Independence Axiom when the DPs are set in sequence)
sequence  1. DP2   2. DP1, DP3
```

### Check the repository

```bash
python3 -m unittest discover -s skills/axiomatic-design/tools -p 'test_*.py'
```

The tests check the worked fixtures from the sources: refrigerator matrices, concurrent engineering table, and house selection (1.32 and 5.0 bits).
They also lint the graph, check built files, check `GLOSSARY.md` copies, run ASD-STE100 checks, run the tool on examples, and check `adx.py` copies.

With your own copies of the two PDFs, run:

```bash
python3 skills/axiomatic-design/tools/quote_check.py --deck <deck.pdf> --paper <paper.pdf>
python3 skills/axiomatic-design/tools/adx.py glossary skills/axiomatic-design/GLOSSARY.md --deck <deck.pdf> --paper <paper.pdf>
```

## Does it work?

Partly shown.
Iteration 1 ran five cases once with its skill and once without.
With the skills, 34 of 34 graded statements passed; without them, 31 of 34 passed.
Only the requirements case clearly separated the two arms: 3 requirements and a stop for confirmation, against 21 requirements and no question.
[The eval record](axiomatic/evals/README.md) holds the full numbers, limits, and follow-up edits.

## Sources

The knowledge graph and [GLOSSARY.md](GLOSSARY.md) restate two documents with slide and page citations.
Neither PDF lives in git, and all drawings are redrawn.

- "Chapter 10: Introduction to Axiomatic Design", MIT OpenCourseWare presentation after N. P. Suh, *Axiomatic Design: Advances and Applications*, Oxford University Press, 2001.
- Aydin Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation", arXiv:2605.25735v1, 25 May 2026.

## Where the other skills come from

| Skill | Copied from | Changes |
|-------|-------------|---------|
| `ousterhout-review`, `simplicity-review` | [abossard/virtucon](https://github.com/abossard/virtucon) at `764e51a` | Rewritten to strict ASD-STE100 with ASD-STE100 output rules. |
| `stop-slop`, with references and checker in [its folder](skills/stop-slop/) | [abossard/stop-slop](https://github.com/abossard/stop-slop) at `066a629` | Moved `references/`, `tools/`, and `LICENSE` into the skill folder and updated `SKILL.md` to strict ASD-STE100. |

## License

[MIT](LICENSE). The `stop-slop` files keep [their own MIT notice](skills/stop-slop/LICENSE).
