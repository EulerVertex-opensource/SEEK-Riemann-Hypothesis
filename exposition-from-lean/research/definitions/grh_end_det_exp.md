---
type: definition
title: "Determinant exponents at the grid nodes $(j,m)$"
status: draft
depends_on: [grh_end_weight_data, grh_grid_index, grh_grid_weight, grh_grid_param]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endDetExp"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "178-178"
  statement_hash: "fe6b4d29a821"
  proof_hash: "fcefc918ef22"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`m`$ for the number of theta lifts of $`D`$ and let $`\Phi_D`$ be the set of infinite places of the CM field $`E`$ of $`D`$. Fix $`z\in\{\mathrm{false},\mathrm{true}\}`$. Set $`I_j=I_z(j,m)`$, the [index set](grh_grid_index.md) of the grid node $`(z,j,m)`$, and $`n_j=|I_j|`$. The specified [end weight data](grh_end_weight_data.md) $`(\kappa^{\mathrm{end}}_z,(e^{\mathrm{end}}_{z,j})_j)`$ of grid $`z`$ consist of three fields.

- A column multiplicity function $`\kappa\colon\Phi_D\times\mathbb N\to\mathbb N`$.
- A determinant exponent family $`e\colon\mathbb N\times\Phi_D\to\mathbb Z`$, written $`e_j(\tau)`$.
- A certificate of the following two properties. First, for every $`j\in\mathbb N`$, one has $`n_j< n_{j+1}`$. At every $`\tau\in\Phi_D`$, the multiplicity $`\kappa(\tau,h)`$ vanishes for every natural number $`h`$ with $`n_j< h< n_{j+1}`$, and

  $`\displaystyle \begin{aligned} e_j(\tau)&=\mathrm{wt}_{z,j}(I_{j+1})(\tau)+\kappa(\tau,n_j),\\ e_{j+1}(\tau)&=\mathrm{wt}_{z,j}(I_j)(\tau). \end{aligned}`$

  Here $`\mathrm{wt}_{z,j}(I)(\tau)=\lfloor (|I|+\mathbf 1_{z=\mathrm{false}})/2\rfloor-w_{j+1}(\tau)`$ is the [grid weight](grh_grid_weight.md), where $`w_{j+1}`$ is the weight of $`D`$ at $`j+1`$, with subtraction in $`\mathbb Z`$. Second, for every natural $`j\le m`$ and every $`\tau\in\Phi_D`$, the integer vector $`\ell_{j,\tau}=-l^{0}_{z,j,m}(\tau)`$, the negative of the [doubled Harish–Chandra parameter](grh_grid_param.md) at $`(z,j,m)`$, is injective on $`I_j`$, and for each $`i\in I_j`$ there exists $`p\in\mathbb N`$ with $`p< n_j`$ such that

  $`\displaystyle \ell_{j,\tau}(i)=2\left(e_j(\tau)+\sum_{p< h< n_j}\kappa(\tau,h)\right)+n_j-1-2p.`$

We write $`e^{\mathrm{end}}_{z,j}`$ for the exponent family projected from this specified record. For every $`j\in\mathbb N`$ and $`\tau\in\Phi_D`$,

```math
e^{\mathrm{end}}_{z,j}(\tau)=e_j(\tau).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L178-L178)

```lean
/-- The determinant exponents e_j that complete κ = `Data.endWeightData` to the weight at the node
(j, m) of grid z. -/
abbrev endDetExp := (D.endWeightData z).2.1
```
