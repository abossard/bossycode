# Worked example: selecting an invoice renderer

This example walks through `axiomatic-select` with a normal system range and evidence labels.
The winning candidate is neither the fastest nor the cheapest option.

<!-- adx info best: A -->

## Steps 1 to 3: ranges and evidence

The billing team confirmed three FRs.
Candidate A is a headless browser that prints the HTML invoice.
Candidate B is a PDF library with a hand-built layout.
Candidate C is a vendor rendering service.
All three keep the FRs independent because the renderer is one DP and changes nothing else.

| FR | Design range | A | B | C | Evidence |
|----|--------------|---|---|---|----------|
| FR1 Render one invoice (s) | <= 3 | N(2.4, 0.5) | N(0.6, 0.1) | 0.8..4.0 | A and B measured on 500 invoices, C stated by the vendor |
| FR2 Golden invoices that match the approved layout (%) | >= 98 | 99..100 | 90..99 | 97..100 | A and B measured on 200 golden invoices, C estimated from a demo |
| FR3 Cost per 1,000 invoices ($) | <= 2 | 1.2..1.8 | 0.1..0.2 | 1.5..3.0 | A and B measured, C stated price tiers |

## Step 4: calculate

```
$ python3 ../tools/adx.py info select-invoice-renderer.md

| FR                                                     | Design range | A             | B             | C             |
|--------------------------------------------------------|--------------|---------------|---------------|---------------|
| FR1 Render one invoice (s)                             | <= 3         | 0.18 (P 0.88) | 0 (P 1.00)    | 0.54 (P 0.69) |
| FR2 Golden invoices that match the approved layout (%) | >= 98        | 0 (P 1.00)    | 3.17 (P 0.11) | 0.58 (P 0.67) |
| FR3 Cost per 1,000 invoices ($)                        | <= 2         | 0 (P 1.00)    | 0 (P 1.00)    | 1.58 (P 0.33) |
| Total                                                  |              | 0.18          | 3.17          | 2.71          |

Best: A with 0.18 bits (probability of meeting every FR 0.88).
```

## Step 5: decide

Recommend A, the headless browser, with 0.18 bits.

- Second-best option: C with 2.71 bits. B finishes last with 3.17 bits even though it is faster and cheaper. B matches the approved layout in only 11 % of cases, and speed cannot fix that.
- All of A's bits come from FR1: 12 % of renders take more than 3 seconds. Keep a warm browser instance to decrease variance, because the mean of 2.4 s already sits inside the design range.
- Weakest input: C's layout range is an estimate from a demo. Even if C matched 100 % of golden invoices, its total would drop to 2.13 bits and still lose to A. Even at C's best stated cost and speed, A still wins, so no extra measurement is necessary.
