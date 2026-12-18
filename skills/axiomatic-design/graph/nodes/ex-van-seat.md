---
id: ex-van-seat
type: example
title: Example: van seat assembly
summary: Ten links can change the seat span. The span must stay at 340 mm so that the seat fits its pins.
sources: suh-ch10 s53-s56 s81
---

A pin-and-latch mechanism lets a person remove and install a van seat. The deck takes the case from Oh (1997) and refers to Example 2.6 of Suh 2001. It does not show a drawing of the seat.

**The need (slide 54).** The distance from the front leg to the rear latch must match the distance between the pins. The two spans must be 340 mm.

**Check each link (slide 55).** Measure how much the seat span changes when one link changes. An error of 1 mm in the 83 mm link changes the span by about 12 mm.

**Keep the span fixed (slide 56).** The deck separates one link from the other nine in its equation. The aim is to keep the span at 340 mm when link lengths change. The deck does not say which link to select or how to use it.

This is a [redundant design](redundant-design.md): more design choices than requirements. The deck lists it as a [common mistake](mistake-excess-dps.md).

## Source notation

The deck calls the distance from the leg to the latch F.
Under "Traditional SPC Approach to Reliability and Quality", step 1 checks how each link changes F. The deck shows only step (a).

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

**The robust design (slide 56):**

```
F  = f(DP1, DP2, ..., DP10)                                        (e)
δF = (∂f/∂DPx) δDPx + sum over the other nine i of (∂f/∂DPi) δDPi   (f)
```

"What we want to do is to make δF=0."

## Links

- illustrates: [robust design](robust-design.md), [redundant design](redundant-design.md)
