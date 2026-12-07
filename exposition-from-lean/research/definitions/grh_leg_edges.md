---
type: definition
title: "Vertical leg edges in a Boolean-indexed grid"
status: draft
depends_on: [grh_vertical_edge, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.legEdges"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "91-91"
  statement_hash: "486a8e92da0c"
  proof_hash: "f50bb4d4d476"
---

## Statement

Fix a [parameter record](grh_parameters_2.md) $`P`$ and a datum $`D'\in\mathrm{Data}(P)`$, where $`\mathrm{Data}(P)`$ is the set of [admissible data](grh_data_2.md) over $`P`$. Write $`m=D'.m`$ for its natural-number component counting theta lifts. For a Boolean grid label $`z\in\{\mathrm{false},\mathrm{true}\}`$ and a natural number $`b`$, we write $`\mathsf E_{z,0,b}`$ for the set of leg edges, the finite set of ordered pairs of nodes in $`(\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N)^2`$ given by

```math
\mathsf E_{z,0,b}=\{((z,0,i),(z,0,i+1))\mid i\in\mathbb N,\ b\le i< m\}.
```

Each pair is the [vertical edge](grh_vertical_edge.md) directed from $`(z,0,i)`$ to $`(z,0,i+1)`$. The lower endpoint $`b`$ of the index interval is included and the upper endpoint $`m`$ is excluded. The set is empty when $`b\ge m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L91-L91)

```lean
/-- The set of edges from (0, i) to (0, i + 1) in grid z, for b ≤ i < m. -/
def legEdges (z : Bool) (b : ℕ) := (Ico b D'.m).image (verticalEdge z 0)
```
