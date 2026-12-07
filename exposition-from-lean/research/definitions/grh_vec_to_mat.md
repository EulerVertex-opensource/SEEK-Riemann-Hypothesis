---
type: definition
title: "Matrix from a function on pairs of indices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vecToMat"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "244-244"
  statement_hash: "9d275e4a2e9e"
  proof_hash: "39474e5f3069"
---

## Statement

Let $`m'`$, $`m`$ be arbitrary index sets and $`R`$ an arbitrary set. For a function $`y\colon m'\times m\to R`$, we write $`\mathrm{vec}^{-1}(y)`$ for the matrix with row index set $`m'`$, column index set $`m`$, and entries in $`R`$, given for every $`i\in m'`$ and $`j\in m`$ by

```math
\mathrm{vec}^{-1}(y)_{ij}=y((i,j)).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L244-L244)

```lean
/-- Turns a function y on pairs of indices into the matrix with entries y(i,j). -/
def vecToMat (y : m' × m → R) := of fun i j ↦ y (i, j)
```
