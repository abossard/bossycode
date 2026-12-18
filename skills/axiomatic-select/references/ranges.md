# Range table format

Use this Markdown format for `adx.py info`:

```markdown
| Requirement     | Design range | A           | B        | Evidence             |
|-----------------|--------------|-------------|----------|----------------------|
| Render time (s) | <= 3         | N(2.4, 0.5) | 0.8..4.0 | A measured, B stated |
```

Supported range formats: `a..b` (uniform), `<= x`, `>= x`, `x +/- t`, and `N(mean, sd)`.
Use `N(mean, sd)` or a measured share for values with a long tail.
