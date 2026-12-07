---
type: definition
title: "Cardinality bound for matrices on a grid edge"
status: draft
depends_on: [grh_grid_modulus, grh_data_n, grh_m_fold_twist]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.tupleBound"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "53-53"
  statement_hash: "3dee7c9ae8be"
  proof_hash: "05578576934a"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter set, $`D'`$ admissible data for $`P`$, and $`\vartheta`$ an $`m`$-fold [twist](grh_m_fold_twist.md) of $`D'`$, where $`m`$ is the number of theta lifts of $`D'`$. Let $`E`$ be the CM field of $`D'`$ and let $`\mathfrak m_\vartheta`$ be the ideal of the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$. Write $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$ for its finite residue ring. The modulus is the product of the chosen places above the primes $`g(0)`$ and $`g(1)`$ of $`D'`$, raised to the power $`b_1`$, and multiplied by the product of the places in $`Q_\vartheta`$. For $`j\in\mathbb N`$, set $`n_j=k+j(t+1)`$ (the [rank at stage](grh_data_n.md) $`j`$), where $`r`$ is the row rank of $`D'`$, $`t=5r`$ and $`k=\max\{r+1-m,0\}`$. We write $`N_\vartheta`$ for the natural number

```math
N_\vartheta=|R_\vartheta|^{(2n_m)^2}.
```

This is the number of $`2n_m\times 2n_m`$ matrices over $`R_\vartheta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L53-L53)

```lean
/-- The number |R|^((2n_m)²), R the residue ring of `Data.gridModulus`; used as a bound for the
number of matrices on an edge. -/
abbrev tupleBound := card (D'.gridModulus ϑ).ResRing ^ (2 * D'.n D'.m) ^ 2
```
