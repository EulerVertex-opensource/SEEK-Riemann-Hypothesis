---
type: definition
title: "Families of chosen standard fillings over places with a common row type"
status: draft
depends_on: [grh_weyl_index_fam, grh_rank_at, grh_std_tableau, grh_is_std_tableau_set]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeylIndex"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "98-98"
  statement_hash: "1c36c6b642e0"
  proof_hash: "35845a8d9a20"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a set of places. Let $`n`$ be a finite set, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, so $`\kappa_\tau=\kappa(\tau)\colon\mathbb N\to\mathbb N`$ is the multiplicity (column) data at the place $`\tau`$. We write $`I_{n,\kappa}`$ for the set of [families of chosen standard tableaux](grh_weyl_index_fam.md) for the constant family of row sets $`\tau\mapsto n`$ and the multiplicities $`\kappa`$.

For a family of finite row sets $`n'=(n'_\tau)_{\tau\in\Phi}`$, the set of [families of chosen standard tableaux](./grh_weyl_index_fam.md) is $`I_{n',\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n'_\tau,|n'_\tau|,\kappa_\tau)`$, where $`|n'_\tau|`$ is the [number of elements of the row set](grh_rank_at.md) at $`\tau`$. For the constant family this gives

```math
I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n,|n|,\kappa_\tau).
```

Here $`\mathcal T^{\mathrm{std}}(m,N,k)`$ is the set of [chosen standard tableaux](grh_std_tableau.md): an element is a filling $`T`$ that lies in the finite set $`S_*(m,N,k)`$ of fillings chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) for row set $`m`$, height datum $`N`$ and column data $`k`$.

Parameters: $`\Phi`$ carries no finiteness assumption. The finite row set $`n`$ is shared by all places, and $`\kappa`$ is the per-place multiplicity function. The definition introduces no data of its own: the value of a family at a place is a filling in the chosen set. The definition is meaningful when $`\Phi`$ is empty (there is a single, empty family) and when $`|n|=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L98-L98)

```lean
/-- The type of families of chosen standard fillings over the places, in the case where the row
type is the same finite type n at every place. -/
abbrev WeylIndex n [Fintype n] κ := @WeylIndexFam Φ n _ κ
```
