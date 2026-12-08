---
name: axiomatic-select
description: Select from candidate designs with the Information Axiom. For each functional requirement, compare the design range with each candidate system range and select the candidate with the lowest information content in bits. Use when comparing libraries, vendors, architectures, settings, or plans against tolerances, service levels, or budgets, or when the user asks which option is most likely to meet all requirements.
---

# Select with the Information Axiom

Do these five steps in order:

1. **List one row per FR with its design range.** Ask for any missing design range, and mark every assumed range.
2. **Label the evidence source for each candidate range.** Use `measured` (own test, own load), `stated` (vendor or author), or `estimated`.
3. **Set aside coupled candidates.** If you keep one, tell the user that its total understates the risk because bits add only for independent FRs.
4. **Calculate with the tool, not by hand.** Run `python3 tools/adx.py info <file>` (resolve the path relative to this file).
5. **Select the winner and list reversal thresholds.** Use no weights. Name the second-best option, the costliest FR, and every `stated` or `estimated` cell that reverses the rank.

Use this Markdown table format for `adx.py info`:

```markdown
| FR              | Design range | A           | B        | Evidence             |
|-----------------|--------------|-------------|----------|----------------------|
| Render time (s) | <= 3         | N(2.4, 0.5) | 0.8..4.0 | A measured, B stated |
```

Supported range formats: `a..b` (uniform), `<= x`, `>= x`, `x +/- t`, and `N(mean, sd)`.
Use `N(mean, sd)` or a measured share for values with a long tail.
Fewest bits wins, and zero overlap on one FR removes a candidate.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, with [GLOSSARY.md](GLOSSARY.md) as the only list of permitted Axiomatic Design terms.
- Answer first in the person's own words: which option wins, its overall probability, and what reverses the decision. Give probabilities, and mention bits only when the person uses them.
- Put the table after the answer, and leave no extra files.
- For saved files, run `python3 tools/adx.py stelint <file>`.

Worked example: [rendering invoices](examples/select-invoice-renderer.md).
