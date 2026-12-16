---
name: axiomatic-review
description: Review an existing design, architecture, diff, or codebase for coupling with Axiomatic Design. Recover functional requirements and design parameters, fill a design matrix from evidence, classify it, and recommend the smallest repair that restores independence. Use when one fix breaks another requirement, when one setting tunes multiple behaviors, when modules change together, or when the user asks for a coupling review.
---

# Axiomatic review

Read implementation and test files without changing them. Save only the requested review file.

Follow these seven steps:

1. **Find the FRs.** Use tests, contracts, service levels, and the issue as evidence. Module names do not show what must hold. Record each design range and its source, or mark it `inferred`.
2. **Find the DP for each FR.** Identify what a maintainer changes to meet each FR. Record FRs without their own DP and DPs with no FR.
3. **Fill the design matrix from evidence.** Mark `X` if a change to a DP can move an FR out of range. Label each `X` as `ran`, `read` (file and line), or `history`. Mark unchecked cells with `?`.
4. **Classify the matrix.** Run `python3 tools/adx.py matrix <file>` from the directory of this file.
5. **Keep decoupled designs.** Report the sequence and recommend no change to the structure. Two FRs often share a DP. An unstable FR is a robustness issue.
6. **Recommend the smallest repair.** Try these in order: record the sequence, remove one coupling mark, add or split a DP, replace a DP. Question the FRs last. Classify the repaired matrix.
7. **List what is uncertain.** Name every `?` cell, every inferred FR, and every part that you did not examine.

## Writing rules

Use strict ASD-STE100:

- Use active voice, simple tenses, and one topic per sentence.
- Use at most 20 words per procedural sentence and 25 per descriptive sentence.
- Use at most 6 sentences per paragraph and 3 words per noun cluster.
- Use no em dashes, no contractions, and no Latin abbreviations.
- Use approved ASD-STE100 words and the terms in [GLOSSARY.md](GLOSSARY.md).
- In the person's words, say if each requirement can change on its own and what one change removes coupling. Put glossary terms and tool output below the answer.
- Resolve questions yourself when you can, instead of pointing to another skill.
- For saved files, run `python3 tools/adx.py stelint <file>`.

For a leaky interface, use `ousterhout-review`.
For shared state or the order of effects, use `simplicity-review`.
Signs of coupling in code: [signs of coupling](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/sw-coupling-signals.md).
Full review example: [a retry policy](examples/review-retry-policy.md).
