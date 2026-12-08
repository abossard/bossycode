---
id: information-content
type: equation
title: Information content
summary: The formula I = log2(1/P) gives the information content of one FR, where P is the probability of success. The value uses bits, sums for an uncoupled design, and equals infinity when P is zero.
sources: suh-ch10 s15 s73 s75 s80
skills: axiomatic-select
---

Slide 73 gives the quantity: "Information content I is defined in terms of the probability of satisfying a given FR."

```
I = log2(1/P) = −log2 P
```

For n FRs, the deck gives a sum, "in the general case of n FRs for an uncoupled design":

```
I = Σ log2(1/Pi) = −Σ log2 Pi        for i = 1 to n
```

Slide 75 tells how to find P in a real system. The designer sets the [design range](design-range.md) and finds the [system range](system-range.md) from the candidate design. Asr is the system range area, and Acr is the [common range](common-range.md) area:

```
I = log2(Asr / Acr)                  (1.9)
I = Σ log2(1 / Acr)                  (1.10)
```

The second form holds because Asr equals 1.0 in most cases. It sums the values for the n FRs.

Some values:

| P | I in bits |
|---|-----------|
| 1 | 0 |
| 0.5 | 1 |
| 0.4 | 1.32 |
| 0.25 | 2 |
| 0 | infinite |

The bit is the unit. The result table on slide 80 has the heading "[bits]". A design that always works needs no information. When the two ranges do not overlap, the information content equals infinity, and the design cannot meet that FR (slide 80).

The [Information Axiom](information-axiom.md) calls for the design with the smallest total. The deck gives the worked [buying a house](ex-buying-a-house.md) case.

The tool computes the same numbers from a table of ranges: `python3 ../../tools/adx.py info <file>`.

**Deck erratum.** Slide 80 says that the values were "computed using Eq. (1.8)". Slide 75 numbers the two formulas 1.9 and 1.10.

## Links

- requires: [common range](common-range.md), [design range](design-range.md), [system range](system-range.md)
- part-of: [Information Axiom](information-axiom.md)
