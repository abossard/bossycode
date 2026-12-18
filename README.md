# bossycode

One plugin with design skills for coding agents.
The skills and their output rules follow strict ASD-STE100. The [glossary](skills/axiomatic-design/GLOSSARY.md) lists the permitted Axiomatic Design terms.

Refer to the [installation guide](INSTALL.md) to install the plugin or select skills. Refer to the [tool guide](skills/axiomatic-design/tools/README.md) for commands and tests.

| Skill | Use it to |
|-------|-----------|
| [axiomatic-design](skills/axiomatic-design/SKILL.md) | Tell about Axiomatic Design from cited notes and select the right skill below. |
| [axiomatic-formulate](skills/axiomatic-formulate/SKILL.md) | Turn customer needs into a minimum set of independent functional requirements with design ranges. |
| [axiomatic-decompose](skills/axiomatic-decompose/SKILL.md) | Select one design parameter per functional requirement and check the design matrix at every level. |
| [axiomatic-select](skills/axiomatic-select/SKILL.md) | Select from candidate designs by probability of success, measured in bits. |
| [axiomatic-review](skills/axiomatic-review/SKILL.md) | Find coupling in an existing design or codebase and recommend the smallest repair. |
| [ousterhout-review](skills/ousterhout-review/SKILL.md) | Review architecture for deep modules and information hiding. |
| [simplicity-review](skills/simplicity-review/SKILL.md) | Review code for data, calculations, actions, and effect order. |
| [theory-building](skills/theory-building/SKILL.md) | Build a concise theory of a codebase from raw code, `git` history, Domain Storytelling, agreed words, and one high-level map. |
| [stop-slop](skills/stop-slop/SKILL.md) | Write text that a person reads at normal speed in strict ASD-STE100. |

## The axiomatic skillset

Read the [overview](skills/axiomatic-design/CORE.md) for Nam P. Suh's method. The diagram shows how the skills work together.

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

The five axiomatic skills use shared resources in [`axiomatic-design`](skills/axiomatic-design/):

- **A glossary** in [`GLOSSARY.md`](skills/axiomatic-design/GLOSSARY.md): 85 Axiomatic Design terms in strict ASD-STE100 with cross-references. We checked each term against the presentation or research paper.
- **A knowledge graph** in [`graph/`](skills/axiomatic-design/graph/): 100 short notes with typed links and citations to slides or pages. Start with [the map](skills/axiomatic-design/graph/MAP.md) or search [the index](skills/axiomatic-design/graph/INDEX.md). The software notes (`sw-*`) give our interpretation.
- **Drawings** in [`visuals/`](skills/axiomatic-design/visuals/): SVG figures that we redrew for light and dark mode.
- **A tool**, [`adx.py`](skills/axiomatic-design/tools/adx.py), checks designs and builds the graph.
- **Answer rules** in [`WRITING.md`](skills/axiomatic-design/WRITING.md) tell the skills how to write and check their answers.

Browse the notes and drawings in the [online explorer](https://abossard.github.io/bossycode/) or in [the local explorer](skills/axiomatic-design/graph/explorer.html).

## Does it work?

In Iteration 1, each of five cases ran once with its skill and once without.
With the skills, 34 of 34 graded statements passed. Without them, 31 of 34 passed.

Only the requirements case showed a clear difference. With the skill, it gave 3 requirements and asked for confirmation. Without it, it gave 21 requirements and asked no question.
Refer to [the eval record](axiomatic/evals/README.md) for the full results, limits, and later edits.

## Sources

The knowledge graph and glossary restate two documents with slide and page citations.
Git contains neither PDF. We redrew all the drawings.

- "Chapter 10: Introduction to Axiomatic Design", MIT OpenCourseWare presentation after N. P. Suh, *Axiomatic Design: Advances and Applications*, Oxford University Press, 2001.
- Aydin Homay, "A Deep Dive into Axiomatic Design, Part I: Problem Formulation", arXiv:2605.25735v1, 25 May 2026.

## Where the other skills come from

| Skill | Copied from | Changes |
|-------|-------------|---------|
| `ousterhout-review`, `simplicity-review` | [abossard/virtucon](https://github.com/abossard/virtucon) at `764e51a` | Rewritten to strict ASD-STE100 with ASD-STE100 output rules. |
| `stop-slop`, with references and checker in [its folder](skills/stop-slop/) | [abossard/stop-slop](https://github.com/abossard/stop-slop) at `066a629` | Moved `references/`, `tools/`, and `LICENSE` into the skill folder and updated `SKILL.md` to strict ASD-STE100. |

## License

[MIT](LICENSE). The `stop-slop` files keep [their own MIT notice](skills/stop-slop/LICENSE).
