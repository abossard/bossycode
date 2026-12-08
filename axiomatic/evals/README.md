# Eval record

Each skill keeps eval cases in `skills/<skill>/evals/<case>/`: `prompt.md`, `case.yaml`, one file per statement in `graders/`, and inputs in `files/`.
That layout matches `claude plugin eval`.
Subagents ran Iteration 1 instead of that command.

`triggers/` holds ten queries per skill for description tuning.
We have not run that tuning yet.

## Iteration 1, 2026-11-28

We ran five cases, one per skill, once with its skill and once without, on the same model.
One fresh subagent per case graded the two runs against the case statements.
Outputs, grades, and timings sit in [`iteration-1/`](iteration-1/), with summary numbers in [`benchmark.md`](iteration-1/benchmark.md).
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

- Three of the five cases do not separate the two arms. Without any skill, the model found the order, calculated probabilities, and cited web sources.
- The requirements case separates them. With the skill, the answer has 3 requirements and stops for confirmation. Without it, the answer has 21 requirements and asks nobody.
- The review case differs by one word: only the skill run names the repaired matrix class.
- A skill costs approximately 57 % more tokens and 70 % more time.
- Skill answers ran up to twice as long. Graders noted unrequested method terms, tool output, and slide citations in all five cases.

### What the grades miss

Skill runs reproduced every tool number, got one break-even value right (18.5 % against 17 %), and kept sources apart from software notes.

Baseline runs wrote shorter answers, resolved a race condition that the skill run left open, and flagged a technology risk against the range.

### Limits of this run

- One run per case and arm gives no variance estimate.
- The baseline had web access, so citation checks did not separate the arms.
- Skill runs saw their `evals/` folder; three reported seeing it without opening it.
- Graders knew which arm was which.
- Some grading statements are weak. Each `grading.json` holds grader notes on its statements.

### Changes after this run, not measured again

- All skills now enforce strict ASD-STE100 and list permitted Axiomatic Design terms in `GLOSSARY.md`.
- `skills/axiomatic-design/CORE.md` adds answer rules: lead in plain words, hide glossary terms unless needed, and leave no extra files.
- `adx frlint` no longer reads "each" or "continuously" as a range, flags "reliably", and flags product names inside FRs.

### Next

[Issue 8](https://github.com/abossard/bossycode/issues/8) lists harder cases per skill, three runs per arm, no web tools, and calibrated graders.
