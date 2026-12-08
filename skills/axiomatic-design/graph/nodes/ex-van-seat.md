---
id: ex-van-seat
type: example
title: Example: van seat assembly
summary: One FR changes with ten linkage lengths, and the seat span must equal 340 mm. The deck compares the usual sensitivity method with a robust design that sets span change to zero.
sources: suh-ch10 s53-s56 s81
---

A pin and latch mechanism lets a person remove and install a van seat. The deck takes the case from Oh (1997) and points to Example 2.6 of Suh 2001. The deck does not show the seat drawing.

**The FR (slide 54).** When the seat engages the pins, the front-leg to rear-latch distance must equal the pin distance. That distance is 340 mm. The seat linkages set the distance, which the deck calls F.

**The traditional approach (slide 55).** Under the heading "Traditional SPC Approach to Reliability and Quality", the deck shows step 1 of the usual method. The step checks how each link length changes the error in F.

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

An error of 1 mm in L56 moves F by about 12 mm. The deck shows only step (a) of the traditional method.

**The robust design (slide 56).** The design has one FR and ten DPs, the ten linkages:

```
F  = f(DP1, DP2, ..., DP10)                                        (e)
δF = (∂f/∂DPx) δDPx + sum over the other nine i of (∂f/∂DPi) δDPi   (f)
```

"What we want to do is to make δF=0." Equation (f) sets one linkage, DPx, apart from the other nine. The deck stops there and gives no rule for selecting or using DPx.

This design has more DPs than FRs, so the deck's definition on slide 71 makes it a [redundant design](redundant-design.md). The deck later lists "Having more DPs than the number of FRs" among the common mistakes ([mistake iii](mistake-excess-dps.md)).

## Links

- illustrates: [robust design](robust-design.md), [redundant design](redundant-design.md)
