---
type: definition
title: "Vertical edge of a Boolean-indexed grid"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.verticalEdge"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "84-84"
  statement_hash: "fc24cdd51dae"
  proof_hash: "1429dd1b9c7f"
---

## Statement

For a Boolean grid label $`z\in\{\mathrm{false},\mathrm{true}\}`$ and natural numbers $`a,b\in\mathbb N`$, the vertical edge at $`(z,a,b)`$ is the ordered pair
```math
\bigl((z,(a,b)),\,(z,(a,b+1))\bigr),
```
which we write $`((z,a,b),(z,a,b+1))`$. Each endpoint consists of the grid label and a pair of natural-number coordinates. The first endpoint has coordinates $`(a,b)`$ and the second has coordinates $`(a,b+1)`$ in the same grid.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L84-L84)

```lean
/-- The edge of grid z from the node (a, b) to the node (a, b+1), as an ordered pair of nodes. -/
abbrev verticalEdge (z : Bool) (a b : ℕ) := ((z, a, b), z, a, b + 1)
```
