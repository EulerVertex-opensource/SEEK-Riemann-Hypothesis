---
type: definition
title: "Linear isomorphism with algebraic forms at the definite grid endpoint"
status: draft
depends_on: [grh_grid_space, grh_end_weight_data, grh_grid_index, grh_grid_signs, grh_grid_param, grh_space_is_std, grh_is_hc_param_2, grh_ds_kernel, grh_alg_form, grh_weyl_index, grh_emb_fin, grh_weight_rep, grh_std_space_2, grh_to_alg_form, grh_of_alg_form, grh_highest_vector, grh_gram_form, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endToAlgForm"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "219-219"
  statement_hash: "643bf57c9cfd"
  proof_hash: "1120bf44f740"
uses_definitions: [grh_type_kernel]
---

## Statement

Let $`P`$ be a parameter datum, let $`D\in\mathrm{Data}(P)`$ be admissible data, and let $`z`$ be a Boolean. Write $`E`$ for the CM field of $`D`$, let $`\Phi`$ be the set of infinite places of $`E`$, and let $`m`$ be the number of theta lifts of $`D`$. Set $`I=I_z(0,m)`$, the [index set](grh_grid_index.md) of the grid node $`(z,0,m)`$, and let $`V=V_z(0,m)=V^{(0)}_z(0,m)`$ be the [space at the grid node](grh_grid_space.md) $`(0,m)`$ of grid $`z`$ with offset zero. Its sign vector is $`\varepsilon=\epsilon^{0}_{z,0,m}`$, the [signs](grh_grid_signs.md) at that node, and set $`\ell=-l^{0}_{z,0,m}`$, the pointwise negative of the [doubled Harish–Chandra parameter](grh_grid_param.md) there. The signs are all $`+1`$ because [all grid signs at offset zero](../assets/grh_grid_signs_eq_one.md) are $`+1`$ when the column index is at least $`m`$, and the definition uses that $`V`$ is a [standard space](grh_space_is_std.md).

Take the column multiplicities $`\kappa=\kappa^{\mathrm{end}}_z\colon\Phi\times\mathbb N\to\mathbb N`$ and the family of determinant exponents $`e^{\mathrm{end}}_{z,j}\colon\Phi\to\mathbb Z`$ from the first two components of the [end weight data](grh_end_weight_data.md) of grid $`z`$. The last component of that datum gives that $`-l^{0}_{z,j,m}`$ is [twice the Harish–Chandra parameter](grh_is_hc_param_2.md) of $`(\kappa,e^{\mathrm{end}}_{z,j})`$ at every $`j\le m`$. Let $`h_0`$ be that component evaluated at $`j=0`$ and $`0\le m`$. Thus $`h_0`$ certifies that $`\ell`$ is a doubled Harish–Chandra parameter for $`(\kappa,e^{\mathrm{end}}_{z,0})`$.

Let $`K=e_{\ell,\varepsilon}`$ be the [archimedean type kernel](grh_type_kernel.md) for the doubled parameter $`\ell`$ and signs $`\varepsilon`$, given by

```math
K(x)=\prod_{w\in\Phi}e_{\ell_w/2}(x_w),\qquad x\in G_\infty=\prod_{w\in\Phi}U(\mathrm{diag}\varepsilon)(\mathbb C),
```

where $`e_{\ell_w/2}`$ is the [discrete-series kernel](grh_ds_kernel.md) with Harish–Chandra parameter $`\ell_w/2`$. Each factor is the formal degree times the complex conjugate of the discrete-series coefficient. The domain $`\mathcal A(V,K)`$ consists of complex-valued functions on $`G_\infty\times G_f`$ that are automorphic for $`V`$, are bounded, and satisfy $`R_\infty(K)F=F`$ whenever $`K`$ is integrable, where $`R_\infty(K)`$ is right convolution by $`K`$. Here $`G_f`$ is the unitary group of the identity form on $`I`$ over the finite adeles of $`E`$.

The codomain is the space $`\mathcal A^{\mathrm{sm}}_{\kappa,e^{\mathrm{end}}_{z,0}}(I)`$ of [algebraic forms](grh_alg_form.md). These are functions $`\phi\colon G_f\to W`$, where $`W=\mathbb C^{I_{I,\kappa}}`$ with $`I_{I,\kappa}`$ the [Weyl index set](grh_weyl_index.md), whose stabilizer under right translation is open and which satisfy $`\phi(\gamma_f g)=\rho(\gamma)\phi(g)`$ for every $`\gamma\in U(1)(E)`$ and $`g\in G_f`$. Here $`U(1)`$ denotes the unitary group of the identity matrix on $`I`$, $`\gamma_f`$ is the [finite adelic component](grh_emb_fin.md) of $`\gamma`$, and $`\rho`$ is the [weight representation](grh_weight_rep.md) of weight $`(\kappa,e^{\mathrm{end}}_{z,0})`$, both taken for the [standard space](grh_std_space_2.md) on $`I`$.

We write $`y\mapsto\phi_y`$ for the complex-linear equivalence $`T`$ from this domain to this codomain given by the [equivalence](grh_to_alg_form.md) $`F\mapsto\phi_F`$ for $`V`$ and $`h_0`$. It is the inverse of the [highest-vector coefficient map](grh_of_alg_form.md) $`\phi\mapsto F_\phi`$ corestricted to $`\mathcal A(V,K)`$. Explicitly, in the standard model let $`v^+=v^+_{\kappa,\ell}`$ be the [highest weight vector](grh_highest_vector.md), let $`\langle\cdot,\cdot\rangle_{G_{I,\kappa}}`$ be the [Gram form](grh_gram_form.md) (conjugate-linear in its first argument), and let $`\rho_\infty=\overline\rho_{\kappa,e^{\mathrm{end}}_{z,0}}`$ be the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md). The two maps are

```math
(T^{-1}\phi)(x,g)=\bigl\langle v^+,\rho_\infty(x^{-1})\phi(g)\bigr\rangle_{G_{I,\kappa}},\qquad
(TF)(g)=\int_{G_\infty}\bigl(|I_{I,\kappa}|\,F(x,g)\bigr)\,\rho_\infty(x)v^+\,d\mu_\infty(x),
```

where $`\mu_\infty`$ is the archimedean Haar measure used in the equivalence $`F\mapsto\phi_F`$. The mutually inverse identities and complex linearity are those of this specialization of $`F\mapsto\phi_F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L219-L219)

```lean
/-- The linear isomorphism from forms at the definite node (0, m) of grid z onto smooth
algebraic forms of weight (`Data.endWeightData`, `Data.endDetExp`). -/
def endToAlgForm := (D.gridSpace 0 z 0 _).toAlgForm ((D.endWeightData z).2.2.2 0 zero_le)
```
