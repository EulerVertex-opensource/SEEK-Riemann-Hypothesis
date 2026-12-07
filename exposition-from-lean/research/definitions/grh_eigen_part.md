---
type: definition
title: "Simultaneous Hecke eigenspace with prescribed scalars"
status: draft
depends_on: [grh_data_chosen, grh_data_e, grh_fin_place, grh_is_split_off_level, grh_principal_forms, grh_row_index, grh_space_2, grh_parameters_2, grh_data_2, grh_hecke_operator]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "140-140"
  statement_hash: "83255c8212f1"
  proof_hash: "55e87dcda20c"
---

## Statement

Let $`D`$ be [admissible data](grh_data_2.md) for the [parameter record](grh_parameters_2.md) $`P`$. Write $`E_D`$ for its [CM field](grh_data_e.md) and $`I_{Y_0}`$ for its [basis index set](grh_row_index.md). For a sign assignment $`s:I_{Y_0}\to\{\pm1\}`$, let $`V`$ be a [Hermitian space with a chosen adelic frame](grh_space_2.md) over $`E_D`$ on $`I_{Y_0}`$, with Gram matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place.

Write $`\Sigma_f(E_D)`$ for the set of [finite places](grh_fin_place.md) of $`E_D`$, the height-one spectrum of its ring of integers, and take $`\mathbb N`$ to include zero. For each $`x=(w,j)\in\Sigma_f(E_D)\times\mathbb N`$, let $`T_x`$ be the operator induced by the [Hecke algebra element](grh_hecke_operator.md) $`T_{w,j}`$ on the space $`\mathcal F_D(V)`$ of [principal-level forms](grh_principal_forms.md). Given any function $`p:\Sigma_f(E_D)\times\mathbb N\to\mathbb C`$, the $`p`$-part is the complex subspace of $`\mathcal F_D(V)`$ on which every $`T_x`$ acts by the scalar $`p(x)`$.

```math
\mathcal F_D^{\mathrm{eig}}(V,p)
:=\bigcap_{x\in\Sigma_f(E_D)\times\mathbb N}\ker(T_x-p(x)\mathrm{id})
=\{f\in\mathcal F_D(V):\ \forall x\in\Sigma_f(E_D)\times\mathbb N,\ T_xf=p(x)f\}.
```

Let $`S`$ be the set of [underlying finite places of the indexed chosen places](grh_data_chosen.md), and write $`\bar w`$ for the complex conjugate of $`w`$. For $`x=(w,j)`$, $`T_x`$ is the restricted split Hecke operator when $`w`$ is [split and away from the level](grh_is_split_off_level.md), meaning that $`w`$ is split and $`\{w,\bar w\}\cap S=\varnothing`$. In every other case $`T_x`$ is the zero operator. The intersection includes all pairs, so a nonzero value of $`p(x)`$ at any pair with $`T_x=0`$ forces the subspace to be $`\{0\}`$. The zero form belongs to the subspace for every choice of $`p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L140-L140)

```lean
noncomputable def Data.eigenPart (p : _ → ℂ) := ⨅ x, ((D.heckeOperator x).1 V).eigenspace (p x)
```
