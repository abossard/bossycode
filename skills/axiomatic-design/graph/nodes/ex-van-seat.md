---
id: ex-van-seat
type: example
title: Example: van seat assembly
summary: One FR changes with ten linkage lengths, and the seat span must equal 340 mm. The deck compares the usual sensitivity method with a robust design that sets span change to zero.
sources: suh-ch10 s53-s56 s81
---

A pin-and-latch mechanism lets a person remove and install a van seat. The deck takes the case from Oh (1997) and refers to Example 2.6 of Suh 2001. It does not show a drawing of the seat.

**The FR (slide 54).** When the seat engages the pins, the distance between the pins must match the distance from the front leg to the rear latch. Both must be 340 mm. The seat linkages determine the distance from the leg to the latch, which the deck calls F.

**The traditional approach (slide 55).** Under "Traditional SPC Approach to Reliability and Quality", step 1 checks how the length of each link affects the error in F.

| Link | Nominal length (mm) | Sensitivity (mm/mm) |
|------|---------------------|---------------------|
| L12 | 370.00 | 3.29 |
| L14 | 41.43 | 3.74 |
| L23 | 134.00 | 6.32 |
| L24 | 334.86 | 1.48 |
| L27 | 35.75 | 6.55 |
| L37 | 162.00 | 5.94 |
| L45 | 51.55 | 11.72 |
| L46 | 33.50 | 10.17 |
| L56 | 83.00 | 12.06 |
| L67 | 334.70 | 3.71 |

An error of 1 mm in L56 changes F by about 12 mm. The deck shows only step (a) of the traditional method.

**The robust design (slide 56).** The design has one FR and ten DPs, the ten linkages:

```
F  = f(DP1, DP2, ..., DP10)                                        (e)
δF = (∂f/∂DPx) δDPx + sum over the other nine i of (∂f/∂DPi) δDPi   (f)
```

"What we want to do is to make δF=0." Equation (f) separates one linkage, DPx, from the other nine. The deck does not say how to select or use DPx.

Under the definition on slide 71, this is a [redundant design](redundant-design.md) because it has more DPs than FRs. The deck later lists "Having more DPs than the number of FRs" as a common mistake ([mistake iii](mistake-excess-dps.md)).

## Links

- illustrates: [robust design](robust-design.md), [redundant design](redundant-design.md)
