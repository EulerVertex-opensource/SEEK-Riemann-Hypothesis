---
type: definition
title: "Projected Poincaré map on ramified columns"
status: draft
depends_on: [grh_data_g, grh_ramified_columns, grh_data_rows, grh_good_proj_translate, grh_poincare, grh_scaled_inclusion, grh_column, grh_ramifying_op, grh_principal_forms, grh_space_y, grh_principal_rep, grh_chosen_place, grh_data_chosen, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.projectedPoincare"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "120-121"
  statement_hash: "0e09421ed404"
  proof_hash: "448c0307bcba"
uses_definitions: []
---

## Statement

For any parameter object $`P`$, admissible datum $`D`$ over $`P`$, and $`s\in \mathsf G`$, the projected Poincaré map is the complex-linear composite of the scaled inclusion, the Poincaré map, and the scaled range-restricted action of $`e_0`$ after translation by $`s`$.

Put
```math
\mathcal C_{\mathrm{ram}}=\mathrm{im}(R_{\mathcal P_\pi})\subseteq \mathcal C_D,\qquad V=\mathcal F_D(Y_0),
```
```math
\rho=\rho_{D,Y_0},\qquad Q=\rho^{\mathrm{alg}}(e_0),\qquad \mathrm{im}(Q)=\mathcal R_D.
```
Here $`\mathcal C_{\mathrm{ram}}`$ is the [ramified column subspace](grh_ramified_columns.md) of the [column space](grh_column.md) $`\mathcal C_D`$, the image of the [ramifying operator](grh_ramifying_op.md) for the entire finite indexing set $`\mathcal P_\pi`$; $`V`$ is the space of [principal-level forms](grh_principal_forms.md) on the [chosen framed space](grh_space_y.md) $`Y_0`$; $`\rho`$ is the [residue-group representation](grh_principal_rep.md) on $`V`$; $`\rho^{\mathrm{alg}}`$ is the algebra homomorphism induced by the representation; and $`\mathcal R_D`$ is the [space of rows](grh_data_rows.md). Let $`c_D\in\mathbb C^\times`$ be the fixed witness selected in the [seesaw identity](../assets/grh_data_seesaw.md) for $`D`$, let $`\iota_R:\mathcal C_{\mathrm{ram}}\hookrightarrow \mathcal C_D`$ be inclusion, and write $`Q_R:V\to \mathcal R_D`$ for $`Q`$ with its codomain restricted to its range. The composite $`c_D\,\iota_R`$ is the [scaled inclusion](grh_scaled_inclusion.md) $`i_N`$. We write $`P_s^{\mathrm{proj}}`$ for the map
```math
P_s^{\mathrm{proj}}:\mathcal C_{\mathrm{ram}}\longrightarrow_{\mathbb C}\mathcal R_D,
\qquad
P_s^{\mathrm{proj}}
= N_D\,Q_R\circ\rho(s)\circ \mathcal P_D\circ(c_D\,\iota_R),
```
where $`\mathcal P_D`$ is the [Poincaré series map](grh_poincare.md), or, equivalently, for every $`\varphi\in \mathcal C_{\mathrm{ram}}`$,
```math
P_s^{\mathrm{proj}}(\varphi)
=N_D\,Q_R\!\left(\rho(s)\left(\mathcal P_D(c_D\,\iota_R(\varphi))\right)\right).
```
The scalar $`N_D`$ is the cardinality $`|\mathsf G|`$ viewed in $`\mathbb C`$, with the convention that the cardinality of an infinite set is zero. The group appearing here is the [product of general linear groups at the chosen places](grh_data_g.md)
```math
\mathsf G=\prod_{(i,w)\in\bigsqcup_i \mathcal P_i}
\mathrm{GL}_{I_Y}\!\left(k_w\right),
```
where $`\mathcal P_i`$ is the set of [chosen places above](grh_chosen_place.md) $`g_i`$, $`(i,w)\mapsto w`$ is the [projection to the underlying place](grh_data_chosen.md), $`I_Y`$ is the set of [row indices](grh_row_index.md), and $`k_w`$ is the residue field at $`w`$. The scalar $`c_D`$ means the underlying nonzero complex number of the selected unit, with that selection fixed independently of $`s`$ and $`\varphi`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L120-L121)

```lean
noncomputable abbrev Data.projectedPoincare (s : D.G) : D.ramifiedColumns →ₗ[ℂ] D.rows :=
  D.goodProjTranslate s ∘ₗ D.poincare ∘ₗ D.scaledInclusion
```
