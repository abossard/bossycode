---
name: axiomatic-select
description: Select from candidate designs with the Information Axiom. For each functional requirement, compare the design range with each candidate system range and select the candidate with the lowest information content in bits. Use when comparing libraries, vendors, architectures, settings, or plans against tolerances, service levels, or budgets, or when the user asks which option is most likely to meet all requirements.
---

# Choose what is most likely to work

| Start with | Finish with |
|------------|-------------|
| Options and their possible results | The most likely choice and what would change the result |

This skill needs [axiomatic-design](../axiomatic-design/SKILL.md) in the same parent directory.

## Compare the options

1. **List the permitted results.** Name one need in each row. Ask for missing ranges and mark any assumptions.
2. **Label the evidence for each candidate range.** Use `measured` for your own tests under your load. Use `stated` for figures from the vendor or author, and `estimated` for estimates.
3. **Set coupled candidates aside.** If you keep one, say that its total understates the risk. Add scores only for independent needs.
4. **Calculate with the tool.** Use the [range table format](references/ranges.md). Run `python3 ../axiomatic-design/tools/adx.py info <file>` from the directory of this file.
5. **Select the best option without weights.** Rule out options that cannot meet a need. The lowest [score](../axiomatic-design/graph/nodes/information-content.md) gives the most likely option. Name the next best option and the need that adds most to the score. Give the value at which each `stated` or `estimated` cell would change the ranking.

## Answer and example

Follow the [answer rules](../axiomatic-design/WRITING.md).
Name the best option, give its overall probability of success, and say what changes the choice. Mention bits only if the person uses them.

Worked example: [rendering invoices](examples/select-invoice-renderer.md).
