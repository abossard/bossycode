---
name: axiomatic-review
description: Review an existing design, architecture, diff, or codebase for coupling with Axiomatic Design. Recover functional requirements and design parameters, fill a design matrix from evidence, classify it, and recommend the smallest repair that restores independence. Use when one fix breaks another requirement, when one setting tunes multiple behaviors, when modules change together, or when the user asks for a coupling review.
---

# Axiomatic review

Keep implementation and test files read-only.
Save only the review file that the user asked for.

Do these seven steps in order:

1. **Take FRs from what must hold.** Read tests, contracts, service levels, and the issue, not module names. Record each design range and source, or mark it `inferred`.
2. **Find the DP for each FR.** Identify what persons change to make each FR hold. Record any FR without its own DP and any DP with no FR.
3. **Fill the design matrix from evidence.** Put `X` when a DP change can push an FR out of range. Label each `X` as `ran`, `read` (file and line), or `history`, and put `?` for unchecked cells.
4. **Classify with the tool.** Run `python3 tools/adx.py matrix <file>` (resolve the path relative to this file).
5. **Keep decoupled designs.** Report a decoupled design with its sequence and recommend no restructure. Note that two FRs on one DP is common, and an unstable FR is a robustness issue.
6. **Recommend the smallest repair.** Order: record the sequence, cut one coupling mark, add or split a DP, replace a DP, question the FRs. Classify the repaired matrix.
7. **List remaining uncertainty.** Name every `?` cell, every inferred FR, and every part that you did not examine.

## Writing rules

Write all output text in strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Keep procedural sentences to 20 words or less, and descriptive sentences to 25 words or less.
- Keep paragraphs to 6 sentences or less, and noun clusters to 3 words or less.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use only approved ASD-STE100 words, with [GLOSSARY.md](GLOSSARY.md) as the only list of permitted Axiomatic Design terms.
- Answer first in the person's own words: can each requirement change independently, and what one change fixes coupling. Keep glossary terms and tool output below the answer.
- Finish open points yourself when you can instead of naming another skill.
- For saved files, run `python3 tools/adx.py stelint <file>`.

When the cause is a leaky interface, use `ousterhout-review`.
When the cause is shared state or effect order, use `simplicity-review`.
Signs of coupling in code: [signs of coupling](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/sw-coupling-signals.md).
Full review example: [a retry policy](examples/review-retry-policy.md).
