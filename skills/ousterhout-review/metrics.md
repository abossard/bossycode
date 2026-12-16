# Metric interpretation

Use measurements to find links to review and compare designs before and after a change.
A conformance check tests a rule that the project declares.
Read a diagnostic metric in light of what the boundary must do.

## Select evidence

State what nodes and edges represent, what the graph covers, and which links it omits.
Keep type-only links, runtime imports, possible calls, traces, and co-change separate.
Package graphs show workspace components or external packages, not internal code boundaries.
For before-and-after checks, keep the same scope, grouping, and filters.
When boundaries change, show which old parts correspond to which new parts.

## Read the signals

| Signal | Check | Limit |
|--------|-------|-------|
| Dependency rules | A forbidden or mandatory link | The rule must come from the planned architecture |
| Cycles or strong components | Mutual links between owners | Recursion and workflow loops are separate questions |
| Fan-in and fan-out | Direct callers and callees | A useful shared module can have high fan-in |
| Reverse reachability | Callers exposed to a supplier change | Reachability shows exposure, not edit count |
| Public interface surface | Rules, order, and errors callers must know | Export or parameter count alone misses depth |
| Cohesion and leaked data | Unrelated duties or details crossing a boundary | Class metrics need a class model |
| Churn and co-change | Hotspots and hidden coordination | Bulk commits and generated code add noise |
| Function complexity | Branches that make local code hard to read | It misses module placement and public contracts |

If edges point from caller to supplier, trace incoming edges to see which callers a supplier change can affect.
A static graph shows the links that its parser can find, not every path at runtime.

When tools report CBO, LCOM, instability, or abstractness, read their definitions and counting units.
Mark undefined values. Use class metrics only where a class model fits.

Lower scores alone do not prove that a design is better. Neither do fewer files or an extra wrapper.
Use thresholds only when the project can justify them. Report the costs instead of combining them into one score.
