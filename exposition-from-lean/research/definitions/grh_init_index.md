---
type: definition
title: "Initial basis indices"
status: draft
depends_on: [grh_data_n, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.InitIndex"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "255-255"
  statement_hash: "63b8cdebedf3"
  proof_hash: "053c52d77a82"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$, each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and each $`j\in\mathbb N`$, let $`m`$ and $`r`$ be the number of theta lifts and the row rank of $`D`$. Set $`k=\max(r+1-m,0)`$, $`t=5r`$, and let $`n_j=k+j(t+1)`$ be the [rank](grh_data_n.md) at stage $`j`$. We write $`\mathrm{Fin}(n_j-1)`$ for the set of initial basis indices

```math
\mathrm{Fin}(n_j-1)=\mathrm{Fin}\bigl(\max(n_j-1,0)\bigr)=\{i\in\mathbb N\mid i<\max(n_j-1,0)\}.
```

The indices are zero-based. Each element is a natural number $`i`$ satisfying the displayed bound. The index set is empty when $`n_j\le 1`$. When $`n_j\ge 2`$, it consists of $`0,\ldots,n_j-2`$, omitting the final basis index $`n_j-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L255-L255)

```lean
/-- The basis indices of X_j other than the last: a set with n_j − 1 elements. -/
abbrev InitIndex := Fin (D.n j - 1)
```
