---
type: definition
title: "The fixed-level subspace at the base of the triangle"
status: draft
depends_on: [grh_tri_form, grh_chosen_level, grh_grid_level_gen, grh_grid_space, grh_grid_index, grh_grid_signs, grh_grid_param, grh_grid_block_equiv, grh_row_parameter, grh_formal_degree, grh_ds_coeff, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triBase"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "68-69"
  statement_hash: "002eb4fbe43b"
  proof_hash: "b7439fd1f386"
uses_definitions: [grh_form_rep, grh_principal_level]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`z`$ be a Boolean. Let $`E`$ be the CM field of $`D`$, the field of $`P`$ at the exponent $`s`$ of $`D`$, and let $`V_z=V^{(0)}_z(0,0)`$ be the [Hermitian space at the grid node](grh_grid_space.md) $`(0,0)`$. For $`z=\mathrm{false}`$, $`V_z`$ is the chosen framed Hermitian space $`Y_0`$. For $`z=\mathrm{true}`$, it is the framed orthogonal sum of $`Y_0`$ and the standard positive line, with the identity relabelling and the signs identified by the [signs at the zero-offset grid node](../assets/grh_grid_signs_zero.md).

Let $`I_z(0,0)`$ be the [index set](grh_grid_index.md) of the node and $`s_z=\epsilon^{0}_{z,0,0}`$ its [signs](grh_grid_signs.md). Write $`G_f`$ for the group of invertible $`I_z(0,0)\times I_z(0,0)`$ matrices $`h`$ over the finite adeles of $`E`$ satisfying $`h^*h=1`$, and $`G_\infty=\prod_{v\mid\infty}U(\mathrm{diag}s_z)`$. At each infinite place $`v`$, use the [doubled Harish–Chandra parameter](grh_grid_param.md) $`\ell_v=l^{0}_{z,0,0}(v)`$, and put $`\lambda_v=\ell_v/2`$. Under the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,0,0}`$, all indices at this node are base indices. On a base index numbered $`a`$ from zero, $`\ell_v(a)=2l^{\mathrm{row}}_v(a)+\delta_z`$, where $`l^{\mathrm{row}}_v`$ is the [row parameter](grh_row_parameter.md) and $`\delta_z=0`$ for false and $`1`$ for true. The archimedean type is the function

```math
e_z(x)=\prod_{v\mid\infty}\deg_{\lambda_v}\,\overline{\psi_{\lambda_v}(x_v)},
```

with the [formal degree](grh_formal_degree.md) $`\deg_{\lambda_v}`$ and the [normalized coefficient](grh_ds_coeff.md) $`\psi_{\lambda_v}`$.

The ambient complex vector space $`\mathcal F^{\triangle}_{z,0,0}`$ of [forms at the triangle node](grh_tri_form.md) consists of functions $`F:G_\infty\times G_f\to\mathbb C`$ such that $`F`$ is automorphic for $`V_z`$ and $`\exists C\in\mathbb R\;\forall x,\ |F(x)|\le C`$, and such that $`R_\infty(e_z)F=F`$ (right convolution) whenever $`e_z`$ is integrable. The vector space operations are pointwise.

Write $`\widehat{\mathcal O}_E`$ for the ring of finite adeles integral at every finite place, $`K_0=G_f\cap\mathrm{GL}_{I_z(0,0)}(\widehat{\mathcal O}_E)`$, and $`\overline{\pi_G}`$ for the [conjugate](grh_pi_g_bar.md) of the image of $`\pi_G`$ in $`\mathcal O_E`$. Define the subgroup $`K_z`$ as follows.

- For $`z=\mathrm{false}`$, $`K_z=K_{\mathrm{chosen}}`$, the [congruence subgroup at the chosen finite places](grh_chosen_level.md), consists of the elements of $`K_0`$ that reduce to the identity in the residue field at every chosen finite place. For each $`i\in\{0,1\}`$, the chosen places in family $`i`$ are those whose prime ideal contains both $`\overline{\pi_G}`$ and $`g(i)`$.
- For $`z=\mathrm{true}`$, $`K_z=K(\overline{\pi_G}^{\,b_1})`$ is the principal level of the [grid level generator](grh_grid_level_gen.md) $`\overline{\pi_G}^{\,b_1}`$. It consists of the elements $`h\in K_0`$ for which every entry of $`h-1`$ lies in $`\overline{\pi_G}^{\,b_1}\widehat{\mathcal O}_E`$.

We write $`\mathcal B_z`$ for the complex submodule

```math
\mathcal B_z=\bigl\{F\in \mathcal F^{\triangle}_{z,0,0}:\ \forall h\in K_z\;\forall x\in G_\infty\times G_f,\ F(x(1,h))=F(x)\bigr\}.
```

Here $`\rho_{V_z,e_z}`$ is the [finite-adelic right-translation representation](grh_form_rep.md), and the level space is taken with its default trivial character in both branches.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L68-L69)

```lean
/-- The space of forms at the base corner of the triangle: forms of level g on Y₀ if z is false,
forms fixed by principal level `Data.gridLevelGen` if true. -/
def triBase : Submodule ℂ (D.TriForm z 0 0) :=
  levelSpace (formRep ..) (z.rec D.chosenLevel (principalLevel _ D.gridLevelGen))
```
