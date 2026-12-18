# Install the skills

## Claude Code

```bash
claude plugin marketplace add abossard/bossycode
claude plugin install bossycode@bossycode
```

Example request: `/bossycode:axiomatic-review Why does every change to the retry settings break something else?`

## GitHub Copilot CLI

```bash
copilot plugin install abossard/bossycode
```

We have not tested this Copilot CLI command yet. Refer to [issue 10](https://github.com/abossard/bossycode/issues/10).

## Install with the skills CLI

Install all skills:

```bash
npx -y skills add abossard/bossycode --skill '*' -a claude-code -a codex -a github-copilot -y
```

For `axiomatic-formulate`, `axiomatic-decompose`, `axiomatic-select`, or `axiomatic-review`, install `axiomatic-design` with it. It supplies the tool, glossary, and answer rules.
Install the two skills for the same agent and in the same location. For example:

```bash
npx -y skills add abossard/bossycode --skill axiomatic-design axiomatic-review -a github-copilot -y
```

To update the skills, run `npx skills update`.
