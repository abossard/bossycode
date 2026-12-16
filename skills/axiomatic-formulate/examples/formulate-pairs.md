# Weak and better FR statements

Compare weak and better statements for the six checks in `axiomatic-formulate`.
Rows marked "paper" restate examples from Homay 2026 and link to the notes for them.
The other rows show software examples.

The tests run `adx frlint` on the first three tables.
For each pair, the tool must flag the weak statement for that table's check and accept the better statement.

## Neutral: a solution inside the FR

| Weak | Better | Where the solution goes | Source |
|------|--------|-------------------------|--------|
| Receive a call over electromagnetic waves | Receive a call | Transmission medium: a DP | paper, [phone](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-phone.md) |
| Store user sessions in Redis | Keep a user signed in across requests for 30 days | Redis: candidate DP | ours |
| Add a CSV export button to the orders page | Give finance the month's orders in a form that their ledger imports | Button and CSV: candidate DPs | ours |
| Send a Slack message when the build fails | Tell the author of a failing build within 2 minutes | Slack: candidate DP | ours |
| Use Kubernetes autoscaling for peak load | Serve the peak of 2,000 requests per second with p95 under 300 ms | Autoscaling: candidate DP | ours |

## Single: two FRs in one statement

| Weak | Better | Source |
|------|--------|--------|
| Make and receive calls | FR1 Receive a call. FR2 Make a call. | paper, [phone](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-phone.md) |
| Go forward and backward | FR1 Go forward. FR2 Go backward. | paper, [road vehicle](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-road-vehicle.md) |
| Validate and store the uploaded file | FR1 Reject a file that the importer cannot read. FR2 Keep an accepted file until it is processed. | ours |
| Bend a titanium tube while keeping its cross-section round | FR1 Bend the tube to prescribed curvatures. FR2 Maintain the circular cross-section. | deck, [tube bending](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-tube-bending.md) |

## Level: too general or too detailed

| Weak | Reason | Better | Source |
|------|--------|--------|--------|
| Fly | Restates the need. No single DP matches it. | Lift, thrust, maneuver | paper, [flying object](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-flying-object.md) |
| Land safely (as a first-level FR) | Comes from lift control, so it is a derived FR. | Write under "lift" after you select its DP | paper, [flying object](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-flying-object.md) |
| Provide a great checkout experience | Restates the business story. | FR1 Take payment for basket items. FR2 Tell the buyer what was ordered and when it arrives. | ours |
| Rotate the refresh token on each use | Comes from selecting tokens first. | Write under "keep non-owners out" after you select tokens | ours |

## Bounded: no design range

| Weak | Better | Source |
|------|--------|--------|
| Measure the tank level | Measure the tank level continuously within 10 ms to 50 ms | paper, [tank level](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-tank-level.md) |
| Control the temperature of the freezer | Control the temperature of the freezer section within -18 C plus or minus 2 C | deck, [refrigerator](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-refrigerator.md) |
| Search should be fast | Return query results with p95 under 200 ms | ours |
| The house must be affordable | Keep the house price below $650,000 | deck, [buying a house](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-buying-a-house.md) |

## Identity: not essential

| Candidate | Result of removing it | Verdict | Source |
|-----------|-----------------------|---------|--------|
| "Stop", for a road vehicle | No longer a road vehicle | Essential | paper, [road vehicle](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-road-vehicle.md) |
| "Mobility", for a phone | Still a phone, no longer a mobile phone | Essential for a mobile phone only | paper, [phone](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/ex-phone.md) |
| "Show a dark theme", for an invoicing tool | Still an invoicing tool | Separate need or out of scope: ask | ours |

## Independent, and constraints that look like FRs

| Statement | Problem | Better | Source |
|-----------|---------|--------|--------|
| FR1 Respond quickly. FR2 Keep p95 latency under 200 ms. | Same requirement twice. | One FR with its design range | ours |
| Keep the monthly cloud bill under $500 | No single DP delivers it and every DP adds cost. | An input constraint | ours, [constraints in software](https://github.com/abossard/bossycode/blob/main/skills/axiomatic-design/graph/nodes/sw-constraints.md) |
| Must be written in Go | Limits solutions and does nothing for the customer. | An input constraint after asking if it is mandatory | ours |
