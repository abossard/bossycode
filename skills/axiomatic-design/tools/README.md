# Axiomatic Design tool

The tool needs Python 3 and uses only its standard library. Run these commands from the root of the repository:

```bash
python3 skills/axiomatic-design/tools/adx.py matrix design.md
python3 skills/axiomatic-design/tools/adx.py info options.md
python3 skills/axiomatic-design/tools/adx.py frlint requirements.md
python3 skills/axiomatic-design/tools/adx.py glossary skills/axiomatic-design/GLOSSARY.md
python3 skills/axiomatic-design/tools/adx.py stelint skills/axiomatic-design/SKILL.md
python3 skills/axiomatic-design/tools/adx.py graph search "design range"
```

Use `--help` to list all commands and options.

## Matrix input

The tool reads Markdown tables directly from design files. Put functional requirements in rows and design parameters in columns:

```markdown
|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | X   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | 0   | X   | X   |
```

Shortened output:

```text
class     decoupled (satisfies the Independence Axiom when the DPs are set in sequence)
sequence  1. DP2   2. DP1, DP3
```

## Check the repository

```bash
python3 -m unittest discover -s skills/axiomatic-design/tools -p 'test_*.py'
```

The tests check the graph, glossary, tool output, and worked examples.

With your own copies of the two PDFs, run:

```bash
python3 skills/axiomatic-design/tools/quote_check.py --deck <deck.pdf> --paper <paper.pdf>
python3 skills/axiomatic-design/tools/adx.py glossary skills/axiomatic-design/GLOSSARY.md --deck <deck.pdf> --paper <paper.pdf>
```
