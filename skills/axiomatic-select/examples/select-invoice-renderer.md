# Worked example: selecting an invoice renderer

Use `axiomatic-select` to compare ranges, including a normal distribution, and label the evidence. Neither the fastest nor the cheapest option meets the requirements most often.

<!-- adx info best: A -->

## Steps 1 to 3: ranges and evidence

The billing team confirmed three FRs.
Candidate A prints the HTML invoice in a headless browser.
Candidate B uses a PDF library and a layout that the team builds by hand.
Candidate C uses a service from a vendor.
Treat the FRs as independent for all three candidates: each renderer is one DP and changes nothing else.

| Requirement | Design range | A | B | C | Evidence |
|----|--------------|---|---|---|----------|
| Render one invoice (s) | <= 3 | N(2.4, 0.5) | N(0.6, 0.1) | 0.8..4.0 | A and B measured on 500 invoices, C stated by the vendor |
| Golden invoices that match the approved layout (%) | >= 98 | 99..100 | 90..99 | 97..100 | A and B measured on 200 golden invoices, C estimated from a demo |
| Cost per 1,000 invoices ($) | <= 2 | 1.2..1.8 | 0.1..0.2 | 1.5..3.0 | A and B measured, C stated price tiers |

## Step 4: calculate

```
$ python3 ../../axiomatic-design/tools/adx.py info select-invoice-renderer.md

| FR                                                     | Design range | A             | B             | C             |
|--------------------------------------------------------|--------------|---------------|---------------|---------------|
| Render one invoice (s)                                 | <= 3         | 0.18 (P 0.88) | 0 (P 1.00)    | 0.54 (P 0.69) |
| Golden invoices that match the approved layout (%)     | >= 98        | 0 (P 1.00)    | 3.17 (P 0.11) | 0.58 (P 0.67) |
| Cost per 1,000 invoices ($)                            | <= 2         | 0 (P 1.00)    | 0 (P 1.00)    | 1.58 (P 0.33) |
| Total                                                  |              | 0.18          | 3.17          | 2.71          |

Best: A with 0.18 bits (probability of meeting every FR 0.88).
```

## Step 5: decide

Select A, the headless browser, with 0.18 bits.

- C is second with 2.71 bits. B is faster and cheaper but comes last with 3.17 bits. B matches the approved layout in only 11 % of cases. Speed does not improve the match.
- Render time accounts for all of A's bits. A takes more than 3 seconds for 12 % of invoices. The mean of 2.4 s is in range. Keep a browser instance warm to reduce variance.
- The least certain input is C's layout range, which comes from a demo. Even at a 100 % match with golden invoices, C would still lose at 2.13 bits. A also wins at C's best stated cost and speed. You do not need more measurements.
