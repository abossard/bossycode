# Worked example: reviewing a retry policy

Use `axiomatic-review` to find why tuning retries for checkout changes other requirements.
The complaint: "every time we tune the retries for checkout, something else breaks."

<!-- adx matrix: coupled, decoupled -->

## 1. FRs and DPs

The inventory client has two settings, `MAX_RETRIES = 5` and `BACKOFF_BASE_MS = 200` (`client/retry.py:8-9`).

| FR | Found in | DP that persons change |
|----|----------|------------------------|
| FR1 Give the caller an answer or an error (within 2 s) | stated: `docs/slo.md:12` | the two settings |
| FR2 Add little load to a failing inventory service (at most 20 % extra requests) | stated: postmortem `docs/incidents/2026-03.md:40` | the two settings |
| FR3 Hide a brief failure from the caller (99 % success while 5 % of tries fail) | inferred from `tests/test_retry.py:31` | the two settings |

## 2. Design matrix as found

|     | MAX_RETRIES | BACKOFF_BASE_MS |
|-----|-------------|-----------------|
| FR1 | X           | X               |
| FR2 | X           | X               |
| FR3 | X           | X               |

Evidence (`read` from `client/retry.py:22-41`): The loop waits for `BACKOFF_BASE_MS * 2**attempt` up to `MAX_RETRIES` times.
The two settings change the total wait (FR1), extra requests (FR2), and the share of successful calls (FR3).
History: In one year, four commits each changed one setting and named a different FR.

```
Matrix 1: 2. Design matrix as found, 3 FRs x 2 DPs
  class     coupled (violates the Independence Axiom)
  why       2 DPs for 3 FRs. Fewer DPs than FRs always gives a coupled design (Theorem 1).
```

## 3. Mistakes that apply

- Too few DPs: You cannot meet three independent FRs with two settings.
- Past fixes left the cause in place. Each commit changed one setting after an incident. The team first recorded FR2 in a postmortem.

## 4. Recommended repair

Give each FR a DP that meets it directly.

| FR | New DP |
|----|--------|
| FR1 | DP1 Call deadline: stop and return an error at 2 s regardless of try count |
| FR2 | DP2 Retry budget: cap retries at 20 % of requests sent in the last 10 s |
| FR3 | DP3 Backoff schedule with jitter inside the deadline and budget |

|     | DP1 | DP2 | DP3 |
|-----|-----|-----|-----|
| FR1 | X   | 0   | 0   |
| FR2 | 0   | X   | 0   |
| FR3 | X   | X   | X   |

```
Matrix 2: 4. Recommended repair, 3 FRs x 3 DPs
  class     decoupled (satisfies the Independence Axiom when the DPs are set in sequence)
  sequence  1. DP1, DP2   2. DP3
```

Only the deadline sets FR1. Only the budget sets FR2.
Tune the backoff schedule last and keep it within the deadline and budget. This keeps FR1 and FR2 within range.
Use the two old settings only in DP3.

All calls share the retry budget. Use `simplicity-review` to check who owns the budget and how calls update it at the same time.

## 5. What stays uncertain

- One test suggests FR3 and its design range. Ask the checkout owner to confirm them.
- One postmortem sets the 20 % limit for FR2.
- The review covers no other callers of the inventory service.
