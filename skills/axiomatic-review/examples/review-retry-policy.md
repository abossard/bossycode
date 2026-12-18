# Worked example: reviewing a retry policy

Use `axiomatic-review` to find why tuning retries for checkout changes other requirements.
The complaint: "every time we tune the retries for checkout, something else breaks."

<!-- adx matrix: coupled, decoupled -->

## 1. Needs and settings

The inventory client has two settings, `MAX_RETRIES = 5` and `BACKOFF_BASE_MS = 200` (`client/retry.py:8-9`).

| Requirement | Found in | Settings |
|----|----------|------------------------|
| Limit the wait (within 2 s) | stated: `docs/slo.md:12` | the two settings |
| Limit extra load (at most 20 % extra requests) | stated: postmortem `docs/incidents/2026-03.md:40` | the two settings |
| Hide brief failures (99 % success while 5 % of tries fail) | inferred from `tests/test_retry.py:31` | the two settings |

## 2. Design matrix as found

|     | MAX_RETRIES | BACKOFF_BASE_MS |
|-----|-------------|-----------------|
| Limit the wait | X | X |
| Limit extra load | X | X |
| Hide brief failures | X | X |

Evidence (`read` from `client/retry.py:22-41`): The loop waits for `BACKOFF_BASE_MS * 2**attempt` up to `MAX_RETRIES` times.
The two settings change the total wait, extra requests, and the share of successful calls.
History: In one year, four commits each changed one setting and named a different FR.

```
Matrix 1: 2. Design matrix as found, 3 FRs x 2 DPs
  class     coupled (violates the Independence Axiom)
  why       2 DPs for 3 FRs. Fewer DPs than FRs always gives a coupled design (Theorem 1).
```

## 3. Mistakes that apply

- Too few DPs: You cannot meet three independent FRs with two settings.
- Past fixes left the cause in place. Each commit changed one setting after an incident. The team first recorded the load limit in a postmortem.

## 4. Recommended repair

Give each need a design choice that meets it directly.

| Requirement | New design choice |
|----|--------|
| Limit the wait | Call deadline: stop and return an error at 2 s regardless of try count |
| Limit extra load | Retry budget: cap retries at 20 % of requests sent in the last 10 s |
| Hide brief failures | Backoff schedule with jitter inside the deadline and budget |

| Requirement | Call deadline | Retry budget | Backoff schedule |
|-----|-----|-----|-----|
| Limit the wait | X | 0 | 0 |
| Limit extra load | 0 | X | 0 |
| Hide brief failures | X | X | X |

```
Matrix 2: 4. Recommended repair, 3 FRs x 3 DPs
  class     decoupled (satisfies the Independence Axiom when the DPs are set in sequence)
  sequence  1. Call deadline, Retry budget   2. Backoff schedule
```

Only the deadline sets the wait limit. Only the budget sets the load limit.
Tune the backoff schedule last. Keep it within the deadline and budget to stay within those limits.
Use the two old settings only in the backoff schedule.

All calls share the retry budget. Use `simplicity-review` to check who owns the budget and how calls update it at the same time.

## 5. What stays uncertain

- One test suggests the requirement to hide brief failures and its design range. Ask the checkout owner to confirm them.
- One postmortem sets the 20 % limit on extra load.
- The review covers no other callers of the inventory service.
