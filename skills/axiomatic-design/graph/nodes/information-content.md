---
id: information-content
type: equation
title: Information content
summary: The formula I = log2(1/P) gives the information content of one FR, where P is the probability of success. The value uses bits, sums for an uncoupled design, and equals infinity when P is zero.
sources: suh-ch10 s15 s73 s75 s80
skills: axiomatic-select
---

Slide 73 gives the definition: "Information content I is defined in terms of the probability of satisfying a given FR."

```
I = log2(1/P) = −log2 P
```

For n FRs, the deck gives a sum, "in the general case of n FRs for an uncoupled design":

```
I = Σ log2(1/Pi) = −Σ log2 Pi        for i = 1 to n
```

Slide 75 shows how to find P for a candidate. Set the [design range](design-range.md) and find the candidate's [system range](system-range.md). Asr is the area of the system range. Acr is the area of the [common range](common-range.md):

```
I = log2(Asr / Acr)                  (1.9)
I = Σ log2(1 / Acr)                  (1.10)
```

When Asr equals 1.0, as it does in most cases, the second form adds the values for the n FRs.

Some values:

| P | I in bits |
|---|-----------|
| 1 | 0 |
| 0.5 | 1 |
| 0.4 | 1.32 |
| 0.25 | 2 |
| 0 | infinite |

The unit is the bit. Slide 80 labels the result column "[bits]". A design that always meets its FR needs no information. If the ranges do not overlap, the design cannot meet the FR and its information content is infinite (slide 80).

The [Information Axiom](information-axiom.md) selects the design with the lowest total. The deck shows the calculation in [buying a house](ex-buying-a-house.md).

The tool computes the same numbers from a table of ranges: `python3 ../../tools/adx.py info <file>`.

**Deck erratum.** Slide 80 says that the values were "computed using Eq. (1.8)". Slide 75 numbers the two formulas 1.9 and 1.10.

## Links

- requires: [common range](common-range.md), [design range](design-range.md), [system range](system-range.md)
- part-of: [Information Axiom](information-axiom.md)
