---
name: axiomatic-select
description: Choose between candidate designs with the Information Axiom. For each requirement compare the range that is acceptable with the range that each candidate delivers, and prefer the candidate with the least information content in bits. Use when comparing libraries, vendors, architectures, configurations or plans against requirements with tolerances, service levels or budgets, when a decision needs more than a list of pros and cons, or when the user asks which option is most likely to meet the requirements.
---

# Select with the Information Axiom

Among designs that keep the FRs independent, the best one is the design most likely to satisfy all of them. That likelihood is the overlap between what is acceptable and what a candidate delivers. Computing it turns a debate about pros and cons into one number per candidate, and every input to that number can be checked.

Read [the one-page core](../../axiomatic/CORE.md) first, unless it is already in this conversation. Paths are relative to this file. The shell starts in the user's project, so resolve a path before running it.

## Steps

1. **Fix the FRs and their design ranges.** One row per FR, with the bounds within which it counts as satisfied. Add a row for each constraint that is a hard limit. When a range is missing, ask the person who owns the requirement. A range that you had to assume is marked as assumed. Done when every row has a range.

2. **Screen with Axiom 1.** The bits of several FRs add up only when the FRs are independent. Mark each candidate `uncoupled`, `decoupled`, `coupled` or `not checked`. Use `axiomatic-review` when a candidate needs its matrix worked out. Set a coupled candidate aside, or keep it and say that its total understates the difficulty. Done when every candidate has a mark.

3. **Get each system range and its evidence.** For every candidate and FR, write what the candidate delivers as a range and label where the range comes from: `measured` (your own test under your own load), `stated` (a vendor's or an author's number), or `estimated`. Done when every cell has a range and a label.

4. **Compute.** Put the ranges in a table and run `python3 ../../axiomatic/tools/adx.py info <file>`.

   ```markdown
   | FR                   | Design range | A           | B        | Evidence          |
   |----------------------|--------------|-------------|----------|-------------------|
   | FR1 Render time (s)  | <= 3         | N(2.4, 0.5) | 0.8..4.0 | A measured, B stated |
   | FR2 Layout match (%) | >= 98        | 99..100     | 97..100  | A measured, B estimated |
   ```

   A range is `a..b`, `<= x`, `>= x`, `x +/- t`, or `N(mean, sd)` for a normal distribution. The tool reads `a..b` as a uniform distribution, as the deck's example does.

5. **Decide, and say what would change the decision.** Recommend the candidate with the fewest bits. A candidate with infinite bits on one FR is out, whatever else it offers. Then state three things: the runner-up and the gap, the FR that costs the winner the most bits with a way to lower them (move the mean toward the target, or cut the variation), and every `stated` or `estimated` cell that would reverse the ranking if it were wrong. Recommend measuring those cells before the choice is final. Done when the recommendation, the runner-up and the weakest input are all stated.

## Keep in mind

- Use no weights. Each FR counts through its own probability. An FR that seems to deserve a low weight may not belong in the minimum set.
- Report the tool's table with the result, so that a reader can check every range.
- A long tail is not uniform. For latency and similar measures give `N(mean, sd)` or the measured share inside the bound.

## Read when

- The worked example with numbers from the deck: [buying a house](../../axiomatic/examples/select-house.md).
- A software choice with measured and stated ranges: [rendering invoices](../../axiomatic/examples/select-invoice-renderer.md).
- What each term means for software and where the method stops: [information content for software choices](../../axiomatic/graph/nodes/sw-information-content.md).
- Lowering the bits of a design that is already chosen: [bias and variance](../../axiomatic/graph/nodes/bias-and-variance.md), [robust design](../../axiomatic/graph/nodes/robust-design.md).
