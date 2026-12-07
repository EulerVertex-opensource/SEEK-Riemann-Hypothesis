---
type: definition
title: "Invariance under the levels at the two grid ends"
status: draft
depends_on: [grh_end_to_alg_form, grh_end_level, grh_parameters_2, grh_grid_index, grh_grid_space, grh_grid_signs, grh_grid_param, grh_type_kernel, grh_ds_kernel, grh_end_weight_data, grh_grid_modulus, grh_node_level, grh_reduce_to_triangle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.FixedByEndLevels"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "222-223"
  statement_hash: "9920e9a3c78d"
  proof_hash: "5e4c18315048"
uses_definitions: [grh_to_alg_form]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), let $`D`$ be admissible data for $`P`$, and let $`\vartheta_1`$ be an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$ and $`E`$ is its CM field. For each $`z\in\{\mathrm{false},\mathrm{true}\}`$, write $`I_z=I_z(0,m)`$ for the [index set](grh_grid_index.md) of the grid node $`(z,0,m)`$, and set $`V_z=V_z(0,m)`$, the [space at that grid node](grh_grid_space.md) with offset zero, $`s_z=\epsilon^{0}_{z,0,m}`$, its [signs](grh_grid_signs.md), and $`\ell_z=-l^{0}_{z,0,m}`$, the pointwise negative of the [doubled Harish–Chandra parameter](grh_grid_param.md). The input is a family $`y=(y_z)_z`$ with $`y_z`$ a form on $`V_z`$ of type $`e_{\ell_z,s_z}`$, the [product kernel over the infinite places](grh_type_kernel.md). Explicitly, $`e_{\ell_z,s_z}(x)=\prod_{v\mid\infty}e_{\ell_z(v)/2}(x_v)`$, where the subscript of each [discrete-series kernel](grh_ds_kernel.md) is its Harish–Chandra parameter. The endpoint space $`V_z`$ is standard, and the end weight data at $`j=0\le m`$ give the doubled parameter $`\ell_z`$, so the [general equivalence with smooth algebraic forms](grh_to_alg_form.md) has domain $`\mathcal A(V_z,e_{\ell_z,s_z})`$ at this endpoint.

Let $`\phi_z=\phi_{y_z}`$ be the image of $`y_z`$ under the [complex-linear isomorphism](grh_end_to_alg_form.md) to smooth algebraic forms of weight $`(\kappa_z,e_{z,0})`$, where $`\kappa_z=\kappa^{\mathrm{end}}_z`$ is the column-multiplicity function and $`e_{z,0}=e^{\mathrm{end}}_{z,0}`$ is the exponent at index $`0`$ supplied by the [end weight data](grh_end_weight_data.md) of grid $`z`$. Let $`G_{f,z}=G_f(E,I_z)`$ be the finite adelic unitary group for the identity form, and let $`K_z=K^{\mathrm{end}}_{z,0}`$ be the [level at the end node](grh_end_level.md) $`(z,0,m)`$. Thus $`K_z`$ consists of the elements of $`K_{0,z}=G_{f,z}\cap\mathrm{GL}_{I_z}(\widehat{\mathcal O}_E)`$ whose reduction modulo the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_{\vartheta_1}`$ lies in the [residue level subgroup](grh_node_level.md) $`\bar K_{\vartheta_1,(z,0,m)}`$. This node subgroup is trivial for $`z=\mathrm{false}`$. For $`z=\mathrm{true}`$ it is the kernel of the map on general linear groups induced by the [reduction to the triangle residue ring](grh_reduce_to_triangle.md) $`a\mapsto a\bmod\mathfrak m^{\triangle}_{\mathrm{true},\vartheta_1}`$.

We say that $`y`$ is fixed by the end levels if
```math
\forall z\in\{\mathrm{false},\mathrm{true}\},\quad \forall k\in K_z,\quad \forall x\in G_{f,z},\qquad \phi_z(xk)=\phi_z(x).
```
Write $`W_z=\mathcal A^{\mathrm{sm}}_{\kappa_z,e_{z,0}}(I_z)`$ for the algebraic form space at endpoint $`z`$. The displayed condition says that each $`\phi_z`$ belongs to the $`K_z`$-fixed subspace $`W_z^\chi`$ of $`W_z`$ under right translation $`R_{\kappa_z,e_{z,0}}`$, with $`\chi`$ the trivial character of $`K_z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L222-L223)

```lean
/-- The two forms, at the nodes (0, m) of both grids, have the levels `Data.endLevel`. -/
abbrev FixedByEndLevels (y : ∀ _, _) := ∀ z,
  D.endToAlgForm z (y z) ∈ levelSpace (algFormRep ..) (endLevel ϑ₁ ..)
```
