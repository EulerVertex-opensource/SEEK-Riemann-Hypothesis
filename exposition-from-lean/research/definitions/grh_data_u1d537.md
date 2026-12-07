---
type: definition
title: "Squared norm determinant of the lift on the row space"
status: draft
depends_on: [grh_data_theta, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_iota_at_level, grh_data_rows, grh_good_forms, grh_space_y, grh_principal_forms]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.𝔷"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "30-30"
  statement_hash: "5961940e214d"
  proof_hash: "177c197bf2e3"
uses_definitions: [grh_inner_at]
---

## Statement

For [parameters](grh_parameters_2.md) $`P`$, [data](grh_data_2.md) $`D`$ over $`P`$, and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, we write $`\mathfrak z(\vartheta)`$ for the square, in $`\mathbb C`$, of the norm determinant of the [theta-lift chain at the prescribed level](grh_iota_at_level.md) $`\iota^{\mathrm{lev}}_{\vartheta}`$ restricted to the row subspace, that is, of the [restricted lift](grh_data_theta.md) $`\Theta_{D,\vartheta}`$:
```math
\begin{aligned}
\mathfrak z &: \mathrm{Twist}^{(m)}\longrightarrow\mathbb C,\\
\mathfrak z(\vartheta)
&:=\lvert\det\Theta_{D,\vartheta}\rvert^2,\\
\Theta_{D,\vartheta}
&:=\iota^{\mathrm{lev}}_{\vartheta}\circ\mathrm{incl}_{\mathcal R_D},\\
\mathcal R_D
&:=\mathcal F_D^{\mathrm{good}}(Y_0).
\end{aligned}
```
Here $`\mathcal R_D`$ is the [row space](grh_data_rows.md), the space of [good forms](grh_good_forms.md) on the [chosen space](grh_space_y.md) $`Y_0`$, and $`\mathrm{incl}_{\mathcal R_D}`$ is the complex-linear subspace inclusion into the space $`\mathcal F_D(Y_0)`$ of [forms fixed by the principal level](grh_principal_forms.md). The rows inherit the [Petersson inner product](../assets/grh_inner_eq_petersson.md) from the forms on $`Y_0`$. The [gap for the signs](../assets/grh_has_gap_signs_y_param_w.md) of $`Y_0`$ holds at every infinite place, so [part 3 of the finite-dimensionality result for principal forms](../assets/grh_principal_forms_finite_dim.md) applies to $`\mathcal F_D(Y_0)`$ and hence its row subspace is finite-dimensional.

The target carries the [algebraic level-form pairing](grh_inner_at.md) at the identity automorphism of $`\mathbb C`$, denoted by $`\langle\cdot,\cdot\rangle_1`$. It is finite-dimensional since evaluation on representatives of the finitely many rational/level double cosets determines a level form and its values lie in a finite-dimensional Weyl space. For any Petersson-orthonormal basis $`(e_i)_{i=1}^d`$ of the rows,
```math
\mathfrak z(\vartheta)
=\det\!\left(\langle\Theta_{D,\vartheta}e_i,\Theta_{D,\vartheta}e_j\rangle_1\right)_{1\le i,j\le d},
```
with the empty determinant equal to $`1`$. Since $`\vartheta`$ is an $`m`$-fold twist, the [lift at the prescribed level is injective](../assets/grh_iota_at_level_injective.md), so its restriction to the rows is an isomorphism onto its range. Thus $`\lvert\det\Theta_{D,\vartheta}\rvert`$ is the modulus of its determinant in orthonormal bases of the rows and the range with the inherited target pairing. This real modulus is viewed in $`\mathbb C`$ before squaring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L30-L30)

```lean
noncomputable def Data.𝔷 ϑ := ((D.Θ ϑ).normDet : ℂ) ^ 2
```
