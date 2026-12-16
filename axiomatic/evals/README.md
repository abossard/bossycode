# Eval record

Each eval case in `skills/<skill>/evals/<case>/` contains `prompt.md`, `case.yaml`, one file per statement in `graders/`, and inputs in `files/`.
The layout matches `claude plugin eval`, but subagents ran Iteration 1 instead.

`triggers/` contains ten queries per skill to help tune its description. We have not run that tuning.

## Iteration 1, 2026-11-28

We used the same model for five cases, one per skill. Each case ran once with its skill and once without.
A fresh subagent graded each pair of runs against the statements for that case.
See [`iteration-1/`](iteration-1/) for outputs, grades, and timings, and [`benchmark.md`](iteration-1/benchmark.md) for totals and averages.
Open `iteration-1/review.html` in a browser to compare the two answers side by side.

| Case | Skill | With skill | Without | Tokens, with and without | Seconds, with and without |
|------|-------|------------|---------|--------------------------|---------------------------|
| parks-the-named-technology | axiomatic-formulate | 7 of 7 | 5 of 7 | 139k, 88k | 399, 206 |
| finds-the-hidden-order | axiomatic-decompose | 6 of 6 | 6 of 6 | 135k, 85k | 325, 163 |
| picks-by-probability | axiomatic-select | 7 of 7 | 7 of 7 | 155k, 95k | 491, 272 |
| one-setting-two-requirements | axiomatic-review | 8 of 8 | 7 of 8 | 174k, 106k | 753, 351 |
| explains-with-citations | axiomatic-design | 6 of 6 | 6 of 6 | 210k, 146k | 453, 431 |
| All | | 34 of 34 | 31 of 34 | mean 163k, 104k | mean 484, 285 |

### What it shows

- Three of the five cases show no difference in grades. Without a skill, the model found the order, calculated probabilities, and cited web sources.
- In the requirements case, the answer with the skill gives 3 requirements and stops for confirmation. The other gives 21 requirements and does not ask for confirmation.
- The review case differs by one word: only the skill run names the repaired matrix class.
- A skill costs approximately 57 % more tokens and 70 % more time.
- Answers with skills were up to twice as long. In all five cases, graders noted method terms, tool output, and slide citations that nobody requested.

### What the grades miss

Runs with skills reproduced every number from the tool and got one break-even value right (18.5 % against 17 %). They kept source claims separate from software notes.

Without skills, the model wrote shorter answers. It resolved a race condition that the skill run left open and flagged a technology risk against the range.

### Limits of this run

- We cannot estimate variance from one run per case in each group.
- The model could use the web without a skill, so the citation checks showed no difference.
- Runs with skills could see the `evals/` folder. Three reported seeing it without opening it.
- Graders knew which runs used a skill.
- Some statements give weak evidence. See `grading.json` for the grader's notes on each statement.

### Changes after this run, not measured again

- All skills require strict ASD-STE100. `GLOSSARY.md` lists the permitted Axiomatic Design terms.
- `skills/axiomatic-design/CORE.md` adds answer rules: lead in plain words, hide glossary terms unless needed, and leave no extra files.
- `adx frlint` no longer treats "each" or "continuously" as a range. It flags "reliably" and product names in functional requirements.

### Next

[Issue 8](https://github.com/abossard/bossycode/issues/8) lists harder cases for each skill, three runs with and without the skill, no web tools, and calibrated graders.
