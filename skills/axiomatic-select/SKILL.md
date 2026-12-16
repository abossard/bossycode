---
name: axiomatic-select
description: Select from candidate designs with the Information Axiom. For each functional requirement, compare the design range with each candidate system range and select the candidate with the lowest information content in bits. Use when comparing libraries, vendors, architectures, settings, or plans against tolerances, service levels, or budgets, or when the user asks which option is most likely to meet all requirements.
---

# Select with the Information Axiom

Follow these five steps:

1. **List the design ranges.** Use one row per FR. Ask for missing design ranges and mark any assumptions.
2. **Label the evidence for each candidate range.** Use `measured` for your own tests under your load. Use `stated` for figures from the vendor or author, and `estimated` for estimates.
3. **Set coupled candidates aside.** If you keep one, say that its total understates the risk. You can only add bits for independent FRs.
4. **Calculate with the tool.** Run `python3 tools/adx.py info <file>` from the directory of this file.
5. **Select the best option without weights.** Name the next best option and the FR with the most bits. For each `stated` or `estimated` cell that can change the ranking, give the value that does so.

Use this Markdown table format for `adx.py info`:

```markdown
| FR              | Design range | A           | B        | Evidence             |
|-----------------|--------------|-------------|----------|----------------------|
| Render time (s) | <= 3         | N(2.4, 0.5) | 0.8..4.0 | A measured, B stated |
```

Supported range formats: `a..b` (uniform), `<= x`, `>= x`, `x +/- t`, and `N(mean, sd)`.
Use `N(mean, sd)` or a measured share for values with a long tail.
Select the candidate with the fewest bits. Rule out any candidate whose ranges do not overlap for even one FR.

## Writing rules

Use strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Use at most 20 words per procedural sentence and 25 per descriptive sentence.
- Use at most 6 sentences per paragraph and 3 words per noun cluster.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words and the terms in [GLOSSARY.md](GLOSSARY.md).
- In the person's words, name the best option, its overall probability of success, and what would change the choice. Give probabilities. Mention bits only if the person uses them.
- Put the table below the answer. Leave no extra files.
- For saved files, run `python3 tools/adx.py stelint <file>`.

Worked example: [rendering invoices](examples/select-invoice-renderer.md).
