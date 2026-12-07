---
type: definition
title: "A matrix as a function on row and column pairs"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "matToVec"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "241-241"
  statement_hash: "bbf6fd858457"
  proof_hash: "ff1babf51bb6"
---

## Statement

Let $`m`$, $`m'`$, and $`R`$ be arbitrary sets. Given a matrix $`x`$ with rows indexed by $`m'`$, columns indexed by $`m`$, and entries in $`R`$, we write $`\mathrm{vec}(x)\colon m'\times m\to R`$ for the function defined by

```math
\mathrm{vec}(x)(i,j)=x_{ij}\qquad\text{for every }i\in m'\text{ and }j\in m.
```

The first component of the pair selects the row, and the second selects the column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L241-L241)

```lean
/-- A matrix x read as the function (i, j) ↦ x_{ij} on pairs (row, column). -/
def matToVec (x : Matrix m' m R) p := x (Prod.fst p) p.2
```
