# Metric interpretation

Use measurements to find links worth a review and to compare a design change.
Conformance checks test a declared rule.
Diagnostic metrics need judgment against the purpose of the boundary.

## Select evidence

State the node unit, edge meaning, scope, and missing links.
Keep type-only links, runtime imports, possible calls, traces, and co-change separate.
Package graphs show workspace components or external packages, not internal code boundaries.
For before-and-after checks, keep the same scope, grouping, and filters.
Tell how old and new parts map when boundaries change.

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

When edges point from caller to supplier, trace incoming edges for supplier-change impact.
A static graph shows possible links under its parser rules, not every runtime path.

When tools report CBO, LCOM, instability, or abstractness, read their definitions and counting units.
Mark undefined cases explicitly, and apply class metrics only where a class model fits.

Smaller scores, fewer files, or an extra wrapper alone do not prove an improvement.
Use thresholds only for justified project rules, and report costs instead of inventing one score.
